- html5, 와 html 의 역사
- 바닐라스크립트에서 모듈을 로드해 오는 방법 [:link:](https://www.youtube.com/watch?v=WHAfp-1JPMg)
- head 태그에 쓰인 meta 태그의 프로퍼티`name, content ...`의 의미
- html 에서 `<script>` 를 어디에다 두면 좋은지 그리고 그 이유
    - defer, async, 코드내의 script 태그 위치 등
- script 태그로 여러 js 파일들을 로드해올 것이다. script 파일들의 순서가 영향이 있는지 정리하기
- javascript 의 모듈시스템  
- SPA
- body 태그 안에 왜 div 태그를 하나만 생성하였는지 정리하기

* * *
1. html5, 와 html 의 역사
html : 인터넷에서 볼수있는 문서를 만들때 사용하는 프로그래밍 언어
html5 : 차세대 웹표준으로 2014년 출시하여 기존 텍스트/하이퍼링크표시에서 다양한
어플리케이션까지 표현,제공하도록 진화한 언어
모든부라우저에서 지원(explorer 8이하 x)
doctype : 문서 내에 그 문서가 특정 문서형식 정의를 따름을 지정
선언된 페이지의 html버전이 무엇인지를 웹브라우저에 알려주는 역할을 선언
ex) <!DOCTYPE html>은 html5를 나타낸다.

1. 바닐라스크립트에서 모듈을 로드해 오는 방법 🔗
import export 사용방법
    <script type = "module" src="app.js"></script>의 type="module"을 사용한다.
    <script type = "module" src="app1.js"></script>

    app.js
    export 변수1 
    export 함수1

    app1.js
    import {변수1,함수1} from "./app.js"

