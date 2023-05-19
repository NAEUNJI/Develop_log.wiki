# [코드카데미] HTML 소개하기

***

> ## 1. HTML 이란?
`HTML`

: **H**yper **T**ext **M**arkup **L**anguage

_“WEB을 만드는 뼈대 역할”_

***

> ## 2. HTML 구성

![](https://raw.githubusercontent.com/NAEUNJI/IMG_public/5040df521d559d1af7d98a401c11fac9f1bfeec7/HTML%20%E1%84%80%E1%85%AE%E1%84%89%E1%85%A5%E1%86%BC.jpg)

***

> ## 3. HTML 구조

![](https://raw.githubusercontent.com/NAEUNJI/IMG_public/5040df521d559d1af7d98a401c11fac9f1bfeec7/HTML%20%E1%84%80%E1%85%AE%E1%84%8C%E1%85%A9.jpg)

**들여쓰기**를 통한 요소 간 관계 및 계층 구조

_“자식 요소는 부모 요소의 행동과 스타일을 상속받는다.”_

ex)

`<body>` 는 `<div>` 의 부모이다.

`<h1>` 과 `<p>` 는 모두 `<div>` 의 자식이다.

`<h1>` 과 `<p>` 는 모두 `<body>` 의 손자이다.

`<h1>` 과 `<p>` 는 서로 형제이다.

***

> ## 4. HTML 태그
> > ### ① `<body>`
**뼈대**

ex)

![](https://github.com/NAEUNJI/IMG_public/blob/b05a0870e81310b40b786599fcc87a75b22759f6/HTML%20%E1%84%90%E1%85%A2%E1%84%80%E1%85%B3%20body.png)

> > ### ② `<p>`
**본문 내용**

ex)

![](https://github.com/NAEUNJI/IMG_public/blob/a1a7a59abad2bd3aaf64d5e22a60aa1dc28efdc5/HTML%20%E1%84%90%E1%85%A2%E1%84%80%E1%85%B3%20p.png)

> > ### ③ `<h1> ~ <h6>`
**제목, 헤드 라인**

_"`<h1>` 이 가장 큰 것"_

_"`<h6>` 이 가장 작은 것"_

ex)

![](https://github.com/NAEUNJI/IMG_public/blob/e531db70842e8130710eb7cb866c345d4c606a34/HTML%20%E1%84%90%E1%85%A2%E1%84%80%E1%85%B3%20h1~h6.png)

> > ### ④ `<div>`

**그룹화**

_"영역으로 묶을 때 사용하는 것"_


> > ### ⑤ `<span>`
**그룹화**

_"영역으로 묶을 때 사용하는 것"_

ex) 둘 다 그룹화지만 `<div>` 와 `<span>` 비교

![](https://github.com/NAEUNJI/IMG_public/blob/4440c81a2a6b49c232d36b25f8a695999a9bd5a1/HTML%20%E1%84%90%E1%85%A2%E1%84%80%E1%85%B3%20div%2C%20span.png)

> > ### ⑥ `<br>`
**줄바꿈**

ex)

![](https://github.com/NAEUNJI/IMG_public/blob/d6699518cbdcd9c492e95619def81a2885ead7a6/HTML%20%E1%84%90%E1%85%A2%E1%84%80%E1%85%B3%20br%20(1).png)
![](https://github.com/NAEUNJI/IMG_public/blob/d6699518cbdcd9c492e95619def81a2885ead7a6/HTML%20%E1%84%90%E1%85%A2%E1%84%80%E1%85%B3%20br%20(2).png)

> > ### ⑦ `id="고유 값"`
**이름**

_"고유 값으로 부르고 싶은 이름을 정의"_

ex)

![](https://github.com/NAEUNJI/IMG_public/blob/c0f288bf993eb48901ed39a29e5e19b813ad783d/HTML%20%E1%84%90%E1%85%A2%E1%84%80%E1%85%B3%20id.png)
> > ### ⑧ `<strong>`
**볼드체**

_"강조하고 싶을 때 사용"_

> > ### ⑨ `<em>`
**기울임꼴**

_"강조하고 싶을 때 사용"_

ex)

![](https://github.com/NAEUNJI/IMG_public/blob/f6f150acd0272fb2ca67a73369cce55c31cc6775/HTML%20%E1%84%90%E1%85%A2%E1%84%80%E1%85%B3%20em,%20strong%20(1).png)
![](https://github.com/NAEUNJI/IMG_public/blob/f6f150acd0272fb2ca67a73369cce55c31cc6775/HTML%20%E1%84%90%E1%85%A2%E1%84%80%E1%85%B3%20em,%20strong%20(2).png)


> > ### ⑩ `<ul>`, `<li>`
**글머리 기호**

_"`<ul>` 이 글머리 기호 서두를 여는 것"_

_"`<li>` 이 글머리 기호 각 항목을 표시하는 것"_

ex)

![](https://github.com/NAEUNJI/IMG_public/blob/568ec3ff41ecb64288186d0e6e71afd09073361d/HTML%20%E1%84%90%E1%85%A2%E1%84%80%E1%85%B3%20ul,%20li%20(1).png)
![](https://github.com/NAEUNJI/IMG_public/blob/568ec3ff41ecb64288186d0e6e71afd09073361d/HTML%20%E1%84%90%E1%85%A2%E1%84%80%E1%85%B3%20ul,%20li%20(2).png)

> > ### ⑪ `<ol>`, `<li>`
**글머리 숫자**

_"글머리 기호와는 다르게 순위를 매길 때 사용"_

_"`<ol>` 이 글머리 숫자 서두를 여는 것"_

_"`<li>` 이 글머리 숫자 각 항목을 표시하는 것"_

ex)

![](https://github.com/NAEUNJI/IMG_public/blob/7db31fbad26fe8be8e68df07e599ecedee4333d8/HTML%20%E1%84%90%E1%85%A2%E1%84%80%E1%85%B3%20ol,%20li%20(1).png)
![](https://github.com/NAEUNJI/IMG_public/blob/cb9d94dd9b342ed69a33d9f9ad0e6648228c90d3/HTML%20%E1%84%90%E1%85%A2%E1%84%80%E1%85%B3%20ol,%20li%20(2).png)


> > ### ⑫ `<img>`
**사진**

**`<img src="이미지 주소.jpg" />`**

_"`src` 는 사진 첨부할 때 사용"_

_"`슬래시(/)` 는 생략 가능"_

ex)

![](https://github.com/NAEUNJI/IMG_public/blob/c7a01db73ad86def48ac7cd871904ce56ffce18e/HTML%20%E1%84%90%E1%85%A2%E1%84%80%E1%85%B3%20img%20src.png)

**`<img src="사진 주소.jpg" alt="사진 설명">`**

_"`alt` 는 사진 위에 마우스 호버하고 설명을 볼 때 사용"_

_"시각 장애인에게 종종 소리 내어 읽기로 유용한 기능"_

ex)

![](https://github.com/NAEUNJI/IMG_public/blob/c7a01db73ad86def48ac7cd871904ce56ffce18e/HTML%20%E1%84%90%E1%85%A2%E1%84%80%E1%85%B3%20img%20alt.png)

> > ### ⑬ `<video>`
**영상**

**`<video src="영상 파일 이름.mp4" width="너비" height="높이" controls>`**

  **`영상을 불러오지 못할 경우 표시할 문구`**

**`</video>`**

_"`src` 는 영상 첨부할 때 사용"_

_"`src` 는 영상 파일 이름이나 영상 주소 모두 가능"_

_"영상 크기는 너비와 높이로 조절 가능"_

ex)

![](https://github.com/NAEUNJI/IMG_public/blob/ce8410efab0ba17b9612ee6430f3db6fa54cdbed/HTML%20%E1%84%90%E1%85%A2%E1%84%80%E1%85%B3%20video.png)
