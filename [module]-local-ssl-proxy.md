## local-ssl-proxy란?

자체 서명 인증서(Self Signed Certificate)를 사용하는 단순한 SSL 프록시이며, local 개발 전용입니다. 간단하게 HTTPS로 서버를 실행시키고 싶을 때 사용할 수 있습니다. 
<details>
<summary>📌참고 - Self Signed Certificate(SSC)란?</summary>

모든 인증서는 발급기관(CA)이 있어야 하나 최상위에 있는 인증기관(ROOT CA)은 서명해줄 상위 인증기관이 없으므로 ROOT CA의 개인키로 스스로 인증서에 서명하여 최상위 인증기관 인증서를 만듭니다.

이렇게 스스로 서명한 ROOT CA 인증서를 Self Signed Certificate(SSC)라고 부립니다.

IE, FireFox, Chrome 등의 Web Browser 제작서는 VeriSign이나 commodo같은 유명 ROOT CA들의 인증서를 신뢰하는 CA로 브라우저에 미리 탑재해 놓습니다.
저런 기관에서 발급된 SSL 인증서를 사용해야 browser에서는 해당 SSL 인증서를 신뢰할 수 있는데 OpenSSL로 만든 ROOT CA와 SSL 인증서는 Browser가 모르는 기관이 발급한 인증서이므로 보안 경고를 발생시킬 것이나, 테스트 사용에는 지장이 없습니다. 

더 자세한 내용은 [이 글](https://www.lesstif.com/system-admin/openssl-root-ca-ssl-6979614.html)을 참고해주세요 :)
</details>

## 사용하게 된 이유
next.js를 https로 접속 가능하게 위해 custom server로 설정하지 않고 빠르고 간단하게 실행시켜서 테스트하려고 사용하게 되었습니다. 

## 사용 방법

1. 아래의 명령어로 local-ssl-proxy를 설치해줍니다.
   ```
   npm install -g local-ssl-proxy
   ```
2. 그리고 웹앱을 실행시켜줍니다.
   저는 개발 모드에서 웹앱을 실행시켜줬기 때문에 아래와 같은 명령어로 실행시켰습니다.     
   꼭 제 명령어가 아닌 서버를 실행시키는 어떤 명령어든 실행시키면 됩니다.     
   혹은 이미 자체적으로 실행하고 있는 서버가 있다면 이 부분은 건너뛰어도 됩니다.     
   ```
   npm run dev
   ```
3. 그 다음 서버가 실행되고 있는 포트를 `--target`뒤에 적어주고, https로 실행될 포트 번호를 `--source` 뒤에 적어줍니다.
   ```   
   local-ssl-proxy --source 3001 --target 3000를 실행시켜줍니다.
   ```
4. https://localhost:3001 로 접속하면 `연결이 비공개로 설정되어 있지 않습니다.`라는 화면이 나타날텐데 이 때 `안전 페이지로 돌아가기 버튼` 옆에 `고급`을 누르고 `안전하지 않음`으로 이동을 하면 https로 접속을 할 수 있게 됩니다. 

## 참고
[local-ssl-proxy](https://www.npmjs.com/package/local-ssl-proxy)
[local-ssl-proxy의 깃헙 저장소](https://github.com/cameronhunter/local-ssl-proxy)