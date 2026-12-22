---
title: "Go로 파일 업로드·공유 서비스 만들기"
date: 2026-12-22 00:00:00 +0900
categories: [개발]
tags: [knights-frontier, go, web-backend, file-upload, security]
---


## 들어가며

이 글에서는 Go로 만든 파일 업로드·공유 서비스의 구현 과정을 정리한다.

이 서비스는 파일을 서버에 올리고, 그 파일을 링크로 다른 사람과 공유하기 위한 웹 서비스다. 파일을 올리면 공유 링크가 만들어지고, 링크를 가진 사람은 그 파일을 받을 수 있다. 웹 브라우저와 `curl` 명령어 둘 다로 쓸 수 있다.

글은 Go 기초, 서버 구현, 업로드 보안 처리, 배포, 동작 확인 순서로 구성했다. 보안 처리는 파일 업로드 기능에서 생길 수 있는 문제(악성 파일 업로드, 서버 파일 접근, 스크립트 실행 등)를 막기 위한 검사들이다.

## 서비스 정보

| 구분 | 내용 |
|---|---|
| 접속 링크 | [https://golang-jade.vercel.app](https://golang-jade.vercel.app) |
| 저장소 | [ksh3317/golang](https://github.com/ksh3317/golang) |
| 언어 | Go 1.27 (표준 라이브러리 `net/http`) |
| 배포 | Vercel (Hobby) |
| 파일 저장소 | Vercel Blob (private) |

업로드는 비밀번호를 아는 사람만 할 수 있고, 다운로드는 링크를 가진 사람 누구나 할 수 있다. 링크는 24시간 뒤 만료된다. 허용하는 형식은 png, jpg, gif, pdf, txt이고 크기는 4MB까지다.

`curl`로 쓰는 방법은 다음과 같다.

```bash
# 업로드: 비밀번호는 실행 후 따로 입력
curl -u x -F "file=@photo.png" https://golang-jade.vercel.app/upload

# 다운로드: 업로드 응답으로 받은 링크 사용
curl -OJ https://golang-jade.vercel.app/d/<ID>
```


## Go 기초

Go는 Google이 만든 컴파일 언어다. 문법이 C와 비슷하지만 메모리 해제를 직접 하지 않아도 되고(가비지 컬렉터), 웹 서버를 만드는 데 필요한 기능이 표준 라이브러리에 들어 있다. 이번에는 외부 프레임워크 없이 표준 라이브러리만 사용했다.

C와 다르거나 C에 없어서 새로 익힌 부분이다.

| 개념 | 설명 |
|---|---|
| `:=` | 변수 선언과 동시에 값을 넣으면 타입을 자동으로 정한다. 타입은 이름 뒤에 쓴다 (`x int`) |
| 반환값 여러 개 | 함수가 결과와 에러를 같이 돌려준다. 예외(try/catch)가 없어서 호출할 때마다 `if err != nil`로 확인한다 |
| `defer` | 함수가 끝날 때 실행할 코드를 미리 등록한다. 파일 닫기를 빠뜨리지 않게 해 준다 |
| 슬라이스, 맵 | 크기가 바뀌는 배열(`[]byte`)과 키-값 저장소(`map[string]string`) |
| 구조체 태그 | `` `json:"name"` ``처럼 필드에 붙이는 표시. JSON으로 바꿀 때 쓸 이름을 정한다 |
| 인터페이스 | 어떤 메서드를 가져야 하는지만 정한 타입. 구현이 여러 개여도 같은 방식으로 쓸 수 있다 |
| 대소문자 | 대문자로 시작하는 이름만 다른 패키지에서 쓸 수 있다 |

에러 처리 형태는 코드 전체에서 계속 나온다.

```go
file, header, err := r.FormFile("file")
if err != nil {
	http.Error(w, "no file", http.StatusBadRequest)
	return
}
defer file.Close()
```

## 구현

### 웹 서버 구조

시스템프로그래밍 수업에서 C로 웹 서버를 만든 적이 있다. 그때는 `socket` → `bind` → `listen` → `accept`로 연결을 받고, 요청 첫 줄을 `sscanf`로 잘라 메서드와 경로를 꺼내고, `HTTP/1.1 200 OK` 같은 응답 헤더를 문자열로 직접 만들어 `write`했다.

Go의 `net/http`는 이 과정을 대신 해 준다. 개발자는 경로마다 실행할 함수(핸들러)만 등록하면 된다.

```go
http.HandleFunc("GET /{$}", index)
http.HandleFunc("GET /upload", uploadPage)
http.HandleFunc("POST /upload", uploadFile)
http.HandleFunc("GET /d/{id}", download)

port := getenv("PORT", "8080")
log.Fatal(http.ListenAndServe(":"+port, nil))
```

| C 코드 | Go |
|---|---|
| `socket`, `bind`, `listen`, `accept` | `http.ListenAndServe` |
| `sscanf`로 메서드·경로 파싱 | `r.Method`, `r.URL.Path`, 등록 패턴(`"POST /upload"`) |
| 응답 문자열을 직접 만들어 `write` | `w`(ResponseWriter)에 쓰기, `w.Header().Set(...)` |
| 프로세스·스레드를 직접 생성 | 요청마다 고루틴을 자동으로 생성 |

핸들러는 `w`와 `r` 두 개를 받는다. `r`은 들어온 요청(경로, 헤더, 업로드된 파일)이고, `w`는 돌려줄 응답을 쓰는 곳이다.

`"GET /d/{id}"`처럼 경로에 `{id}`를 두면 그 자리 값을 `r.PathValue("id")`로 꺼낼 수 있다. 공유 링크의 ID를 이렇게 받는다.

### 업로드

브라우저는 파일을 `multipart/form-data` 형식으로 보낸다. 웹 폼에 `enctype="multipart/form-data"`를 지정하고, `curl`은 `-F` 옵션이 같은 형식으로 보낸다. 그래서 서버 쪽 코드는 하나로 두 방식을 모두 처리한다.

서버는 다음 순서로 요청을 처리한다.

1. 크기 제한
2. 파일 꺼내기 (`r.FormFile`)
3. 업로드 비밀번호 확인
4. 파일 이름 정리
5. 확장자 검사
6. 파일 내용으로 실제 형식 확인
7. 저장, 공유 링크 응답

응답은 요청의 `Accept` 헤더를 보고 나눴다. 브라우저는 `text/html`을 보내므로 클릭할 수 있는 링크가 있는 HTML 화면을 보여 주고, `curl`에는 링크와 만료 시각만 텍스트로 돌려준다.

### 공유 링크

공유 링크는 `https://golang-jade.vercel.app/d/<ID>` 형태다. 링크를 아는 사람만 파일을 받을 수 있으므로, ID를 다른 사람이 추측할 수 없어야 한다.

```go
id := rand.Text()
```

`crypto/rand`의 `rand.Text()`는 보안용 난수로 26글자 문자열(`A~Z`, `2~7`)을 만든다. Go에는 `math/rand`도 있는데, 이쪽은 보안용으로 만든 것이 아니어서 결과를 예측할 수 있다. 링크 ID처럼 추측되면 안 되는 값에는 `crypto/rand`를 써야 한다.

파일은 사용자가 보낸 이름이 아니라 이 ID로 저장한다. 원래 이름과 만료 시각은 `ID.meta` 파일에 JSON으로 따로 저장한다.

```go
type fileMeta struct {
	Name    string    `json:"name"`
	Expires time.Time `json:"expires"`
}
```

### 다운로드

다운로드 요청이 오면 ID 형식을 확인하고, `ID.meta`에서 원래 이름과 만료 시각을 읽은 뒤, 파일 내용을 응답으로 복사한다.

```go
w.Header().Set("Content-Type", "application/octet-stream")
w.Header().Set("Content-Disposition", disposition) // attachment; filename=원래이름
w.Header().Set("X-Content-Type-Options", "nosniff")
w.Header().Set("Cache-Control", "private, no-store")

io.Copy(w, f)
```

헤더의 의미는 보안 처리 부분에서 설명한다.

### 저장소 분리

처음에는 서버 디스크의 `uploads/` 폴더에 저장했는데, 배포 환경에서는 디스크를 쓸 수 없어서(배포 부분 참고) 외부 저장소로 바꿔야 했다. 이때 업로드·다운로드 코드를 고치지 않으려고 저장소를 인터페이스로 분리했다.

```go
type storage interface {
	Put(key string, data []byte) error     // 같은 key가 이미 있으면 실패
	Get(key string) (io.ReadCloser, error) // 없으면 errNotFound
}
```

구현은 두 개다. 내 컴퓨터에서 실행할 때는 로컬 디스크(`localStore`), 배포 환경에서는 Vercel Blob(`blobStore`)을 쓴다. 업로드·다운로드 핸들러는 `Put`과 `Get`만 부르기 때문에 파일이 어디에 저장되는지 신경 쓰지 않는다.

## 보안 처리


### 1. 크기 제한

크기 제한이 없으면 누군가 큰 파일을 계속 보내 서버 저장 공간을 채울 수 있다. `http.MaxBytesReader`로 요청 본문을 4MB까지만 읽게 하고, 넘으면 413(Request Entity Too Large)을 돌려준다.

```go
r.Body = http.MaxBytesReader(w, r.Body, maxUploadSize)
```

Vercel 함수는 요청을 4.5MB까지만 받기 때문에 그보다 조금 작은 4MB로 정했다.

### 2. 확장자 허용 목록

허용할 확장자를 정해 두고 그 외는 전부 거절한다.

```go
var allowedTypes = map[string]string{
	".png":  "image/png",
	".jpg":  "image/jpeg",
	".jpeg": "image/jpeg",
	".gif":  "image/gif",
	".pdf":  "application/pdf",
	".txt":  "text/plain; charset=utf-8",
}
```

반대로 `.exe`, `.php`처럼 막을 확장자를 나열하는 방식은 하나라도 빠뜨리면 그 형식이 그대로 통과한다. `.html`, `.svg`, `.js`처럼 브라우저에서 실행될 수 있는 형식은 일부러 목록에 넣지 않았다. 확장자는 소문자로 바꿔서 비교해 `CAT.PNG` 같은 경우도 처리한다.

### 3. 파일 내용으로 MIME 확인

확장자는 이름만 바꾸면 되므로, 실행 파일을 `cat.png`로 바꿔 올리는 것은 확장자 검사로 막을 수 없다. 업로드 요청 안에 파일의 `Content-Type`도 들어 있지만, 이 값도 보내는 쪽이 마음대로 정할 수 있다(`curl -F "file=@virus.exe;type=image/png"`).

그래서 서버가 파일 앞부분을 직접 읽어 형식을 판별한다. 파일 형식마다 시작 바이트가 정해져 있다(PNG는 `\x89PNG`로 시작한다). `http.DetectContentType`이 앞 512바이트를 보고 형식을 알려 주고, 이 값이 확장자에서 기대한 값과 다르면 거절한다.

```go
buf := make([]byte, 512)
n, err := file.Read(buf)
...
gotType := http.DetectContentType(buf[:n])
if gotType != wantType {
	http.Error(w, "file content does not match extension", http.StatusBadRequest)
	return
}
file.Seek(0, io.SeekStart) // 읽은 위치를 처음으로 되돌림
```

앞부분을 읽은 뒤에는 읽는 위치를 처음으로 되돌려야 한다. 그러지 않으면 앞 512바이트가 빠진 채 저장된다.

### 4. 파일 이름 정리와 경로 조작

예전에 C로 만든 웹 서버에는 요청 경로를 검사 없이 그대로 여는 코드가 있었다.

```c
fd = open(path + 1, O_RDONLY);
```

경로에 `../`를 넣어 상위 폴더로 올라가는 path traversal 공격이 그대로 통한다. `GET /../../../etc/passwd`를 보내면 서버 폴더 밖의 `/etc/passwd`가 열린다.

이번 서비스는 사용자가 보낸 이름을 저장 경로에 쓰지 않는다(저장은 랜덤 ID로 한다). 그래도 이름은 `ID.meta`에 저장되고 다운로드 헤더에 들어가므로 정리해서 쓴다.

```go
func cleanName(name string) (string, bool) {
	name = strings.ReplaceAll(name, "\\", "/") // 윈도우식 경로 구분자 처리
	name = filepath.Base(name)                 // 마지막 부분만 남김
	name = strings.Map(func(c rune) rune {      // 제어 문자 제거
		if unicode.IsControl(c) {
			return -1
		}
		return c
	}, name)
	if name == "" || name == "." || name == "/" || len(name) > 200 {
		return "", false
	}
	return name, true
}
```

### 5. 다운로드 ID 검증

다운로드 경로의 ID도 사용자가 보내는 값이다. `rand.Text()`가 만드는 ID는 항상 26글자이고 `A~Z`, `2~7`만 쓰므로, 이 형식이 아닌 값은 저장소에 접근하기 전에 404로 끝낸다.

```go
func validID(id string) bool {
	if len(id) != 26 {
		return false
	}
	for _, c := range id {
		if !(c >= 'A' && c <= 'Z') && !(c >= '2' && c <= '7') {
			return false
		}
	}
	return true
}
```

### 6. 저장 권한과 덮어쓰기 방지

로컬 디스크에 저장할 때는 폴더를 `0700`, 파일을 `0600`으로 만들어 서버를 실행한 계정만 읽을 수 있게 했다. 파일을 만들 때 `O_EXCL`을 써서 같은 이름이 이미 있으면 덮어쓰지 않고 실패하게 했다. Vercel Blob에 저장할 때도 같은 역할로 덮어쓰기를 허용하지 않는 옵션(`x-allow-overwrite: 0`)을 붙였다.

### 7. 다운로드 응답 헤더

브라우저는 `Content-Type` 헤더를 보고 파일을 어떻게 보여 줄지 정하고, 경우에 따라 내용을 보고 형식을 추측하기도 한다. 업로드된 HTML 파일을 서버가 `text/html`로 내보내면, 링크를 연 사람의 브라우저에서 그 안의 스크립트가 실행된다.

| 헤더 | 역할 |
|---|---|
| `Content-Type: application/octet-stream` | 그냥 바이트 덩어리로 취급하게 해서 브라우저가 내용을 해석하지 않게 한다 |
| `Content-Disposition: attachment; filename=...` | 화면에 열지 말고 원래 이름으로 저장하게 한다 |
| `X-Content-Type-Options: nosniff` | 브라우저가 내용을 보고 형식을 추측하지 못하게 한다 |
| `Cache-Control: private, no-store` | 중간 서버나 브라우저가 파일 사본을 남기지 않게 한다. 링크가 만료된 뒤에도 캐시된 사본이 남아 있는 것을 막는다 |

### 8. XSS 방지

업로드 결과 화면에 파일 이름을 보여 주는데, 파일 이름은 사용자가 정하는 값이다. 이름이 `<img src=x onerror=alert(1)>.txt`이고 이걸 HTML에 그대로 넣으면 브라우저가 이름을 태그로 읽고 스크립트를 실행한다(XSS).

결과 화면은 `html/template`으로 만들었다. 값을 넣을 때 `<`를 `&lt;`, `>`를 `&gt;`로 바꿔서 글자로만 보이게 한다.

```go
var resultPage = template.Must(template.New("result").Parse(`...
<p>업로드 완료: {{.Name}}</p>
<p>공유 링크: <a href="{{.Link}}">{{.Link}}</a></p>
...`))
```

테스트해 보니 두 가지 결과가 나왔다.

- `<script>alert(1)</script>.txt`: 이름 안의 `/` 때문에 `filepath.Base`가 앞부분을 잘라 `script>.txt`만 남았고, 남은 `>`도 이스케이프됐다. 이름 정리와 이스케이프가 둘 다 작동했다.
- `<img src=x onerror=alert(1)>.txt`: `/`가 없어서 이름 정리를 통과했지만, 템플릿이 `&lt;img src=x onerror=alert(1)&gt;.txt`로 바꿔 실행되지 않았다.



### 9. 업로드 인증

외부에 공개하는 서비스라서 누구나 올릴 수 있으면 악성 파일 유포에 쓰일 수 있다. 그래서 업로드는 비밀번호를 아는 사람만 할 수 있게 했다. `curl`은 `-u` 옵션(Basic 인증), 웹은 폼의 비밀번호 칸으로 보낸다. 다운로드는 링크만 있으면 된다.

```go
func checkUploadAuth(r *http.Request) bool {
	if uploadPassword == "" {
		return false
	}
	pw := r.FormValue("password")
	if _, p, ok := r.BasicAuth(); ok {
		pw = p
	}
	got := sha256.Sum256([]byte(pw))
	want := sha256.Sum256([]byte(uploadPassword))
	return subtle.ConstantTimeCompare(got[:], want[:]) == 1
}
```

- 비밀번호는 코드에 쓰지 않고 환경 변수(`UPLOAD_PASSWORD`)로 받는다. 저장소가 공개돼 있어도 비밀번호는 드러나지 않는다.
- 환경 변수가 비어 있으면 업로드를 전부 거절한다. "비밀번호가 없으면 아무나 허용"으로 만들면 설정을 빠뜨렸을 때 서비스가 통째로 열리기 때문에, 설정이 빠졌을 때는 막히는 쪽으로 만들었다.
- 비교는 `==` 대신 `subtle.ConstantTimeCompare`로 한다. `==`는 앞 글자부터 비교하다 다른 글자에서 바로 멈추기 때문에, 맞힌 글자가 많을수록 응답이 아주 조금 늦어진다. 이 시간 차이를 재면 비밀번호를 한 글자씩 알아낼 수 있다(타이밍 공격). 길이 차이도 드러나지 않게 두 값을 SHA-256으로 같은 길이로 만든 뒤 비교한다.

### 10. 링크 만료

공유 링크가 영원히 살아 있으면 링크가 한 번 퍼졌을 때 막을 방법이 없다. 업로드할 때 만료 시각(24시간 뒤)을 저장하고, 다운로드할 때 지났으면 404를 돌려준다. 없는 ID를 요청했을 때와 같은 404라서, 요청한 사람은 링크가 만료된 건지 원래 없던 건지 알 수 없다.

```go
if time.Now().After(meta.Expires) {
	http.NotFound(w, r)
	return
}
```

파일 자체는 Vercel Blob의 보관 기간 옵션(`x-ttl-days: 2`)으로 2일 뒤 자동 삭제되게 했다.

### 11. 에러 내용 숨기기

에러가 나면 사용자에게는 `save failed` 같은 짧은 메시지만 보내고, 자세한 원인은 서버 로그에만 남긴다. 에러 메시지에 서버 내부 경로나 저장소 정보가 들어갈 수 있기 때문이다.


## 배포

### Vercel 배포 설정

Vercel은 GitHub 저장소를 연결하면 push할 때마다 자동으로 다시 배포하고, HTTPS도 자동으로 붙는다.

GitHub에 Vercel 앱을 설치할 때 기본값이 "모든 저장소"에 대한 읽기·쓰기 권한이었는데, Vercel이 다른 저장소까지 건드릴 이유가 없어서 이 프로젝트 저장소 하나만 허용했다.

Vercel에서 Go 서버를 실행하려면 서버가 `PORT` 환경 변수의 포트로 요청을 받아야 해서, 포트를 환경 변수로 받게 바꿨다.

### 디스크에 저장할 수 없는 문제

처음 배포했을 때 업로드는 됐지만 파일 저장 위치가 문제였다. Vercel의 서버는 요청이 올 때만 잠깐 실행되고, 쓸 수 있는 곳은 `/tmp`뿐이며, 이 공간은 그 실행 인스턴스가 꺼지면 사라진다. 업로드를 처리한 인스턴스와 다운로드를 처리하는 인스턴스가 다르면 파일을 찾을 수 없다.

그래서 Vercel이 제공하는 파일 저장소인 Vercel Blob을 비공개(private)로 만들어 사용했다. 비공개 저장소의 파일은 주소를 알아도 바로 열 수 없고, 인증 토큰이 있는 서버만 꺼낼 수 있다. 이 서비스는 다운로드할 때 서버가 만료 시각을 확인하므로, 사용자가 저장소에 직접 접근하지 못하는 편이 맞다.

### Go로 Vercel Blob 쓰기

Vercel Blob은 JavaScript와 Python 공식 라이브러리만 있고 Go 라이브러리는 없다. 공식 문서에도 업로드를 HTTP로 직접 호출하는 방법은 나와 있지 않았다. 그래서 공식 JavaScript 라이브러리(`@vercel/blob`)의 소스 코드를 읽고, 어떤 주소에 어떤 헤더로 요청하는지 확인해서 Go로 같은 요청을 만들었다.

```go
q := url.Values{"pathname": {blobPrefix + key}}
req, _ := http.NewRequest("PUT", blobAPI+"/?"+q.Encode(), bytes.NewReader(data))
req.Header.Set("Authorization", "Bearer "+s.token)
req.Header.Set("x-api-version", blobAPIVersion)
req.Header.Set("x-vercel-blob-store-id", s.storeID)
req.Header.Set("x-vercel-blob-access", "private")
req.Header.Set("x-add-random-suffix", "0")
req.Header.Set("x-allow-overwrite", "0")
req.Header.Set("x-ttl-days", blobTTLDays)
```

읽을 때는 `https://<저장소ID>.private.blob.vercel-storage.com/<경로>`에 같은 인증 헤더를 붙여 요청한다.

### 고정 비밀 키 대신 임시 토큰

저장소에 접근할 때 쓰는 인증 방식은 두 가지다. 하나는 오래 유지되는 읽기·쓰기 토큰인데, 유출되면 토큰을 바꾸기 전까지 누구든 계속 쓸 수 있다. 다른 하나는 OIDC로, Vercel이 요청마다 `x-vercel-oidc-token` 헤더에 2시간 뒤 만료되는 임시 토큰을 넣어 준다.

OIDC를 사용해서 환경 변수에 저장소 키를 따로 넣어 둘 필요가 없었다.

```go
token := r.Header.Get("x-vercel-oidc-token")
```

### 링크가 http로 나온 문제

배포 후 공유 링크가 `http://`로 나왔다. Vercel이 HTTPS 요청을 받아 처리한 뒤 서버에는 일반 http로 넘겨 주기 때문이다. Vercel이 붙여 주는 `X-Forwarded-Proto` 헤더가 `https`면 링크를 `https://`로 만들도록 고쳤다.

http로 접속하면 Vercel이 308 리다이렉트로 https 주소로 보내고, `Strict-Transport-Security` 헤더로 앞으로 https로만 접속하라고 브라우저에 알려 준다.

## 동작 확인

| 테스트 | 결과 |
|---|---|
| 웹 업로드·다운로드 | 성공 |
| `curl` 업로드·다운로드 | 성공 |
| 다른 네트워크(휴대폰 데이터)에서 접속 | 성공 |
| 원본과 받은 파일 SHA-256 비교 | 같음 |
| 비밀번호 없음·틀림 | 401 |
| 허용 안 된 확장자 (`run.sh`) | 400 `file type not allowed` |
| 실행 파일을 png로 위장 (`fake.png`) | 400 `file content does not match extension` |
| HTML을 txt로 위장 | 400 `file content does not match extension` |
| 4MB 초과 | 413 |
| 형식이 틀린 ID | 404 |
| 만료 후 다운로드 | 404 |



## 남은 한계

이 서비스가 막지 못하는 부분은 다음과 같다.

- **업로드 시도 횟수 제한 없음**: 비밀번호 확인을 몇 번 틀려도 막지 않는다. 비밀번호를 계속 바꿔 가며 시도하는 대입 공격을 막으려면 IP별로 실패 횟수를 세서 일정 시간 막는 기능이 필요하다. 비밀번호를 아는 사람이 4MB 이하 파일을 계속 올려 저장소를 채우는 것도 같은 이유로 막지 못한다.
- **비밀번호 확인 전에 파일을 먼저 받음**: 웹 폼은 비밀번호를 파일과 같은 요청 본문에 담아 보내기 때문에, 본문을 읽어야 비밀번호를 꺼낼 수 있다. 그래서 비밀번호가 틀린 요청도 최대 4MB를 받은 뒤에 거절된다.
- **파일 안쪽은 검사하지 않음**: 앞 512바이트로 형식만 확인한다. 정상적인 PNG 뒤에 다른 데이터를 붙이거나, PDF 안에 스크립트를 넣은 경우는 그대로 통과한다.
- **삭제 기능 없음**: 업로드한 사람이 만료 전에 파일을 지울 수 없다. 링크가 만료돼도 저장소의 파일은 보관 기간 옵션(2일)에 따라 남아 있다.
- **링크가 곧 권한**: 다운로드에는 인증이 없어서 링크가 다른 곳에 퍼지면 만료 전까지 누구나 받을 수 있다.

## 배운 점

시스템프로그래밍 수업에서는 C로 웹 서버를 직접 만들면서 서버가 요청을 받고 응답을 돌려주는 과정을 배웠다. 소켓을 열어 연결을 받고, 요청 문자열을 잘라 경로를 꺼내고,응답 헤더를 한 줄씩 만들어 보내는 작업을 모두 코드로 썼다. Go로 같은 일을 해 보니 이 과정 대부분을 표준 라이브러리 net/http가 대신 해 줬다. 경로마다 함수를 등록하고, 요청에서 필요한 값을 꺼내 쓰기만 하면 되었다. 이과정에서 어떤 언어와 라이브러리를 쓰느냐에 따라 직접 해야 할 일이 크게 달라진다는 것을 알게 되었다.

 보안 처리도 비슷했었다. XSS를 막는 이스케이프는 html/template이, 요청 크기 제한은 MaxBytesReader가, 추측할 수 없는 ID는 crypto/rand가 이미 갖고 있었다. Go는 배열 범위를 자동으로 검사하기 때문에 C에서 신경 써야 했던 버퍼 오버플로도 생기지 않는다.

 하지만 무엇을 검사할지는 결국 직접 정해야 했다. 확장자 허용 목록, 파일 내용 확인, 파일 이름 정리, 업로드 인증, 링크 만료는 라이브러리가 알아서 해 주지 않아서 하나씩 만들었다. 경로 조작도 Go라서 막힌 것이 아니다. Go도 ../가 들어간 경로를 넘기면 그대로 연다. 이번에는 사용자가 보낸 이름을 저장 경로에 쓰지 않는 구조로 만들어서 막았다. 라이브러리는 보안에 필요한 도구를 줄 뿐이고, 어디에 어떤 검사를 넣을지는 만드는 사람이 판단해야 한다는 것을 알게 되었다.
