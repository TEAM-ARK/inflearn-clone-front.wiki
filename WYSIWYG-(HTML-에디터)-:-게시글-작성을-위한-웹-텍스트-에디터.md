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
- 작성 예정

## 원문
- [tinyMCE 텍스트 에디터](https://velog.io/@gth1123/tinyMCE-%ED%85%8D%EC%8A%A4%ED%8A%B8-%EC%97%90%EB%94%94%ED%84%B0)
- [웹 WYSIWYG HTML 에디터들](https://velog.io/@gth1123/%EC%9B%B9-WYSIWYG-HTML-%EC%97%90%EB%94%94%ED%84%B0%EB%93%A4)
- [tinyMCE WYSIWYG 사용](https://velog.io/@gth1123/tinyMCE-WYSIWYG-%EC%82%AC%EC%9A%A9)