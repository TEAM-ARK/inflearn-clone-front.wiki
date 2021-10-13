# WYSIWYG
- What You See Is What You Get : 보는 대로 얻는다.
- 문서 편집 과정에서 화면에 포맷된 낱말, 문장이 출력물과 동일하게 나오는 방식

## 1. 인프런에서 사용 중인 에디터
### 인프런에서 사용하는 웹 텍스트 에디터는?

![](https://images.velog.io/images/gth1123/post/b07bdce3-ddea-4521-8eda-8c25ac762e86/image.png)

inflearn에서 tinymce 에디터를 사용 중인 것 같다.

무료 에디터인지 가격정책을 찾아보니 등급별로 제공되는 혜택이 달랐다.

![](https://images.velog.io/images/gth1123/post/9e543ff9-1555-4546-b2c9-a0f1516df5d3/image.png)

### LGPL 라이센스

무료버전 등급을 사용하려 하는데 LGPL 라이센스로 되어 있었고
그것이 무엇인지 찾아보았다.

- [GNU LGPL 위키피디아](https://en.wikipedia.org/wiki/GNU_Lesser_General_Public_License)
- [공개 SW 라이센스 GPL, LGPL, BSD](https://darkpgmr.tistory.com/89)


LGPL은 라이브러리로 사용하여 프로그램을 개발하고 판매/배포할 경우에 소스코드를 공개하지 않아도 되고 LGPL 코드를 사용했음을 명시만 하면 된다.

단, LGPL 코드를 단순히 이용하는 것이 아니라 수정 또는 파생한 라이브러리를 개발하여 배포하는 경우에는 전체 코드를 공개해야 한다.

### 참고
- [공개 SW 라이센스 GPL, LGPL, BSD](https://darkpgmr.tistory.com/89)
- [WYSIWYG 방식이란](https://www.umain.kr/entry/%EC%9C%84%EC%A7%80%EC%9C%84%EA%B7%B8WYSIWYG-%EA%B8%B0%EC%88%A0)

## 2. 다른 에디터들은 어떤 것들이 있는가
이 글은 https://blog.hubspot.com/website/best-wysiwyg-html-editor 를 번역해서 정리한 내용으로 오역이나 의역, 개인 의견이 포함되어 있을 수 있습니다.

### 2-1. CKEditor
![](https://blog.hubspot.com/hs-fs/hubfs/HubSpot%20%7C%207%20Best%20WYSIWYG%20HTML%20Editors.png?width=1500&name=HubSpot%20%7C%207%20Best%20WYSIWYG%20HTML%20Editors.png)
- 브라우저 기반의 서식이 있는 에디터
- 필요한 콘텐츠 처리 기능을 웹으로 가져올 수 있는 플러그인 기반 아키텍처로 확장 가능합니다.
- 거의 15년 동안 시장에서 CKEditor는 광범위한 기능과 레거시 소프트웨어 호환성을 갖춘 가장 평판이 좋은 편집자 중 하나로서 이 목록에 자리를 잡았습니다.
- 사용자에 따르면 설정의 용이성은 최고의 특성 중 하나입니다. CKEditor의 다른 이점으로는 빠른 로딩(개발 시간 절약)과 수동으로 편집하여 서버에 업로드하지 않고도 프로젝트를 즉시 수정할 수 있는 기능이 있습니다.

### 2-2. Editor.js
![](https://blog.hubspot.com/hs-fs/hubfs/HubSpot%20%7C%207%20Best%20WYSIWYG%20HTML%20Editors-4.png?width=1500&name=HubSpot%20%7C%207%20Best%20WYSIWYG%20HTML%20Editors-4.png)
- Editor.js는 오픈 소스 편집기입니다. 이동하고 재정렬할 수 있는 콘텐츠 블록을 편집할 수 있습니다.
- 블록을 클릭하면 해당 특정 블록에 사용할 수 있는 특정 옵션이 표시됩니다. 마찬가지로 텍스트 내용을 클릭하면 텍스트 서식 및 인라인 스타일에 대한 옵션이 나타납니다.
- Editor.js는 API(응용 프로그래밍 인터페이스) 덕분에 확장 및 연결 가능하도록 설계되었습니다. 또한 JSON 출력 형식으로 깨끗한 데이터를 반환합니다.

### 2-3. TinyMCE
![](https://blog.hubspot.com/hs-fs/hubfs/HubSpot%20%7C%207%20Best%20WYSIWYG%20HTML%20Editors-1.png?width=1500&name=HubSpot%20%7C%207%20Best%20WYSIWYG%20HTML%20Editors-1.png)
- TinyMCE는 Evernote, Atlassian 및 Medium을 포함한 많은 제품의 뒤에 있는 서식 있는 텍스트 편집기입니다.
- 개발자에 따르면 TinyMCE의 목표는 다른 개발자가 아름다운 웹 콘텐츠 솔루션을 구축할 수 있도록 돕는 것입니다.
- 통합하기 쉽고 클라우드 기반, 자체 호스팅 또는 하이브리드 환경에 배포할 수 있습니다. 설정을 통해 Angular, React 및 Vue와 같은 프레임워크를 통합할 수 있습니다.
- TinyMCE는 표 생성 및 편집, 글꼴 패밀리 설정, 글꼴 검색 및 교체, 글꼴 크기 변경 등의 기능을 사용하여 디자인을 완벽하게 제어할 수 있습니다.

### 2-4. Quill
![](https://blog.hubspot.com/hs-fs/hubfs/free%20Quill%20WYSIWYG%20editor.jpg?width=1500&name=free%20Quill%20WYSIWYG%20editor.jpg)

- Quill은 확장 및 사용자 정의를 염두에 두고 구축된 무료 오픈 소스 WYSIWYG 편집기입니다.
- 모듈식 아키텍처와 표현형 API 덕분에 Quill 코어로 시작한 다음 모듈을 사용자 정의하거나 필요에 따라 이 서식 있는 텍스트 편집기에 고유한 확장을 추가할 수 있습니다.
- Quill은 모든 사용자 정의 콘텐츠 및 형식을 지원하므로 포함된 슬라이드 데크, 대화형 체크리스트, 3D 모델 등을 추가할 수 있습니다.
- 이 편집기는 완전히 사용자 정의할 수 있고 더 풍부하고 대화형 콘텐츠를 지원할 수 있기 때문에 개인이 소규모 프로젝트와 Fortune 500대 기업 모두에서 사용합니다.

### 2-5. Summernote
- Summernote는 Bootstrap 또는 jQuery로 로드할 수 있는 간단한 WYSIWYG 편집기입니다.
- 플러그인을 사용하여 이 편집기를 사용자 정의하고 확장할 수 있습니다.

### 참고
- https://blog.hubspot.com/website/best-wysiwyg-html-editor

## 3. 에디터 사용해보기
### 에디터 적용하기

회원 가입을 하면 API가 발급된다.
- e.g., asdfasdf
```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://cdn.tiny.cloud/1/asdfasdf/tinymce/5/tinymce.min.js" referrerpolicy="origin"></script>
</head>
<body>
  <textarea>
    Welcome to TinyMCE!
  </textarea>
  <script>
    tinymce.init({
      selector: 'textarea',
      plugins: 'a11ychecker advcode casechange export formatpainter linkchecker autolink lists checklist media mediaembed pageembed permanentpen powerpaste table advtable tinycomments tinymcespellchecker',
      toolbar: 'a11ycheck addcomment showcomments casechange checklist code export formatpainter pageembed permanentpen table',
      toolbar_mode: 'floating', 
      tinycomments_mode: 'embedded',
      tinycomments_author: 'Author name', 
    })
  </script>
</body>
</html>
```
- 발급된 API를 이용해서 tinyMCE WYSIWIG를 사용할 수 있다.

![](https://images.velog.io/images/gth1123/post/b3151ca8-69cc-4e6e-8f01-e3c7d9dbedcb/image.png)

사용 전에 tiny 웹사이트에서 등록한 도메인만 사용이 가능하다.

![](https://images.velog.io/images/gth1123/post/f25995c8-0661-4ec3-b847-6e0c82a6168b/image.png)

- API를 사용하지 않거나 도메인에 등록하지 않으면 아래와 같이 표시 된다.
![](https://images.velog.io/images/gth1123/post/ad4f613a-1a62-4295-a824-30ca366082ce/image.png)

#### react에서 사용하기
- https://www.tiny.cloud/docs/integrations/react/#tinymcereactintegrationquickstartguide

- npm install --save @tinymce/tinymce-react
- .env 파일 만들기
  - REACT_APP_TINYMCE_KEY=[tinyMCE에서 발급받은 API key]
    - 리액트에선 환경변수 앞에 항상 'REACT_APP_'을 붙여줘야 인식한다.

```javascript
    <>
      <Editor
        apiKey={process.env.REACT_APP_TINYMCE_KEY}
        onInit={(evt, editor) => (editorRef.current = editor)}
        initialValue="<p>This is the initial content of the editor.</p>"
        init={{
          height: 500,
          menubar: false,
          plugins: [
            'advlist autolink lists link image charmap print preview anchor',
            'searchreplace visualblocks code fullscreen',
            'insertdatetime media table paste code help wordcount',
          ],
          toolbar:
            'undo redo | formatselect | ' +
            'bold italic backcolor | alignleft aligncenter ' +
            'alignright alignjustify | bullist numlist outdent indent | ' +
            'removeformat | help',
          content_style:
            'body { font-family:Helvetica,Arial,sans-serif; font-size:14px }',
        }}
      />
      <button onClick={log}>Log editor content</button>
    </>
```


### 에디터 세부 설정
- https://www.tiny.cloud/docs/
- https://www.npmjs.com/package/tinymce


## 4. 에디터 적용하기

## 4-1. 이미지 업로드 분석 1
이미지 파일을 웹 텍스트 에디터에서 어떻게 업로드하는지 알아보자.

### 1. 업로드 버튼을 이용하여 이미지 추가

![](https://images.velog.io/images/gth1123/post/7c365020-983f-400a-94a0-3a05d47d5c96/image.png)

이미지 버튼을 누르면 업로드용 모달창 같은 것이 나온다.
업로드 아이콘을 클릭 후 이미지를 업로드를 하면
다음의 순서대로 업로드가 진행된다.

#### 1. 이미지 업로드

![](https://images.velog.io/images/gth1123/post/2e72226b-e0bf-4674-9ec7-ac773fc21c8a/image.png)

![](https://images.velog.io/images/gth1123/post/3f5d4716-259c-46f6-9d89-182c2c88f831/image.png)

![](https://images.velog.io/images/gth1123/post/c2c05c0d-024a-4ae6-b4cf-1bb362dc8a37/image.png)

![](https://images.velog.io/images/gth1123/post/02a56daf-c81b-4c5f-9107-e741e07b439d/image.png)

##### 1-1. 요청
- method: POST
- content-type: multipart/form-data;
- Request URL: `https://www.inflearn.com/api/files/courses/327576`
  - [도메인]/api/files/courses/[강의ID]
  
##### 1-2. 응답
- Status code : 200
- content-type: application/json;
- data
```javascript
{
  "ok": true,
  "id": 170219,
  "user_id": 167086,
  "course_id": 327576,
  "use": "editor",
  "name": "렌더링수정전2.PNG",
  "type": "image/png",
  "size": "79649",
  "url": "https://cdn.inflearn.com/public/files/courses/327576/7eb203ac-647b-46e4-afc7-60400c95e150/렌더링수정전2.PNG",
  "storage": "s3",
  "s3_info": {
    "Key": "public/files/courses/327576/7eb203ac-647b-46e4-afc7-60400c95e150/렌더링수정전2.PNG",
    "key": "public/files/courses/327576/7eb203ac-647b-46e4-afc7-60400c95e150/렌더링수정전2.PNG",
    "ETag": "\"38002127c1060fc6edf794d0b399db62\"",
    "Bucket": "ant-man-live",
    "Location": "https://ant-man-live.s3.ap-northeast-2.amazonaws.com/public/files/courses/327576/7eb203ac-647b-46e4-afc7-60400c95e150/%EB%A0%8C%EB%8D%94%EB%A7%81%EC%88%98%EC%A0%95%EC%A0%842.PNG",
    "VersionId": "g7f9DQ_rt8ey_sUrI9KHhlO65PqxUONs"
  },
  "vimeo_info": null,
  "vimeo_uploaded": false,
  "deleted_file": false,
  "created_at": "2021-10-13T14:37:06.857Z",
  "updated_at": "2021-10-13T14:37:06.857Z",
  "deleted_at": null,
  "vod_id": null,
  "vod_status": null,
  "resource_info": null,
  "vod_info": null,
  "is_uploaded": true,
  "duration": null,
  "is_drm": false,
  "drm_status": "NOT_CONVERTED"
}
```

##### 2. 업로드한 이미지 가져오기
![](https://images.velog.io/images/gth1123/post/e0f22e96-fc52-471d-82b3-5c346c347a13/image.png)

![](https://images.velog.io/images/gth1123/post/27cdf8ce-b91d-45f5-bc09-6b3e059b731d/image.png)
- Request URL을 들어가보니 저장된 이미지가 있는 URL 이다.

##### 2-1. 요청
- method : GET
- Reqeust URL : 업로드한 이미지가 저장되어 있는 스토리지

##### 2-2. 응답
- content-type: image/png

#### 3. 뭔지 모르겠지만 resource 요청
![](https://images.velog.io/images/gth1123/post/651adc83-87ad-4a86-b8fb-39a417649857/image.png)

##### 3-1. 요청
- method: POST
- content-type: text/plain;
- Request Payload
```javascript
[
  "38fc19d0-a391-5948-8881-7c2a531963ce",
  [
    [
      "https://cdn.inflearn.com/public/files/courses/327576/7eb203ac-647b-46e4-afc7-60400c95e150/%EB%A0%8C%EB%8D%94%EB%A7%81%EC%88%98%EC%A0%95%EC%A0%842.PNG",
      35,
      null
    ]
  ]
]
```

##### 3-2. 응답
- status code: 200

#### 4. 뭔진 모르겠지만 ajax-v2 요청
![](https://images.velog.io/images/gth1123/post/1246c9a6-e369-4422-b10f-54ef7772f499/image.png)

##### 4-1. 요청
- Reqeust payload
```javascript
[
  "38fc19d0-a391-5948-8881-7c2a531963ce",
  [["/api/files/courses/327576",[349,22],[0,0],200,"POST"]]
]
```

#### 업로드 후 모달창
![](https://images.velog.io/images/gth1123/post/5cb3a738-3b7f-449a-818b-9733070e73ba/image.png)

- Source : https://cdn.inflearn.com/public/files/courses/327576/7eb203ac-647b-46e4-afc7-60400c95e150/렌더링수정전2.PNG
- Image title: 렌더링수정전2.PNG
- Width / Height : 884 / 739

#### 에디터에서 이미지 확인
![](https://images.velog.io/images/gth1123/post/a5e856b4-3c1a-4c73-a2d0-3fa7d22a6aa1/image.png)
![](https://images.velog.io/images/gth1123/post/901924ef-acc0-4851-8f54-d9f95d044b24/image.png)

- save를 누르면 에디터에 이미지가 추가된다
- 추가된 이미지를 눌러보면 img 태그가 에디터 안에 추가되었고 src 속성에서 가리키는 URL은 업로드 후 응답으로 받은 URL인 것을 확인 할 수 있었다.

### 2. 에디터에 직접 복사하는 방식으로 이미지 추가

![](https://images.velog.io/images/gth1123/post/838483fc-3058-42c6-8bef-66989c9ab9f4/image.png)

- 에디터에 사진을 바로 붙여넣기 하는 방식으로 추가했을 땐 서버로 전송되지 않고 브라우저에서 가지고 있다가 base64 방식으로 전달하는 것 같다.
- 이 경우 사진이 많아져도 전송에 문제가 없는지 궁금하다.

![](https://images.velog.io/images/gth1123/post/66ef52cd-afab-4a43-aa2a-556d5b93d7ec/image.png)

- 10개의 사진을 붙여넣기 방식으로 추가후 전송해서 문제가 없는지 테스트 해보았다.

- 문제 없이 전송이 잘 되었다.

- 저장된 페이지로 이동해서 서버에서 받을 땐 어떻게 받아오는지 확인해 보았다.

#### 업로드 방식으로 추가한 이미지
![](https://images.velog.io/images/gth1123/post/e9b05870-f267-4c2e-a96e-a9b2590c1b4d/image.png)

#### 붙여 넣기 방식으로 추가한 이미지
![](https://images.velog.io/images/gth1123/post/7b907d2f-586f-40a0-bbee-46d074e7782a/image.png)

- 붙여넣기 방식으로 추가한 이미지의 경우 원본 크기를 그대로 살린 것 같아 보였다.
  - Intrinsic size : 원본 사이즈
  - 그래서 파일 크기에서도 차이가 있었다. 
  
- 이미지 태그에 표시되는 것에도 차이가 있었다.
  - 업로드 방식으로 추가한 이미지는 width와 height값 표시되고 파일도 png로 업로드 되었지만, 붙여넣기 방식으로 추가한 이미지는 blob형태로 추가 되었다.
  
- 업로드 되는 위치는 같았다.
  - src="https://cdn.inflearn.com/public/files/courses/327576/7eb203ac-647b-46e4-afc7-60400c95e150/렌더링수정전2.PNG"
  - https://cdn.inflearn.com/public/files/courses/327576/d2a5640d-86b3-42cb-86df-369cc130a304/blob
  - storage도메인/public/files/courses/[강의id]/[알수없는 폴더]/파일명
  
- data-mce-src라는 속성과 src속성에 같은 url이 추가되었다.

오늘은 여기까지 관찰하기로 하고 다음 포스트에서 

- [ ] 업로드 시 서버에서 설정해줘야 되는 것들
- [ ] 전송 시 에디터에서 설정해줘야 하는 것들

에 대해 알아봐야겠다.

## 원문
- [tinyMCE 텍스트 에디터](https://velog.io/@gth1123/tinyMCE-%ED%85%8D%EC%8A%A4%ED%8A%B8-%EC%97%90%EB%94%94%ED%84%B0)
- [웹 WYSIWYG HTML 에디터들](https://velog.io/@gth1123/%EC%9B%B9-WYSIWYG-HTML-%EC%97%90%EB%94%94%ED%84%B0%EB%93%A4)
- [tinyMCE WYSIWYG 사용](https://velog.io/@gth1123/tinyMCE-WYSIWYG-%EC%82%AC%EC%9A%A9)
- [WYSIWYG (이미지)파일 업로드](https://velog.io/@gth1123/WYSIWYG-%EC%9D%B4%EB%AF%B8%EC%A7%80%ED%8C%8C%EC%9D%BC-%EC%97%85%EB%A1%9C%EB%93%9C)