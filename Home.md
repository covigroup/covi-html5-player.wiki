# Covi HTML5 임베디드 플레이어 개발 가이드

- 매체사 UI/UX에 맞는 <strong>컨텐츠를 지원</strong>하기 위해 <strong>Covi Native Item이 적용된 HTML5 임베디드  플레이어</strong>입니다.
- Mobile Web (Android, iOS)를 지원합니다.
- 해당 플레이어에는 매체사의 네이티브한 레이아웃(HTML, CSS) 정보가 포함되어 있습니다.<br>
매체사에서 임의로 레이아웃(HTML, CSS) 변경시 원할하게 동작하지 않을 수 있습니다. 
- 플레이어에는 Covi SDK가 포함되어 있습니다.



----



## Covi Native Item 설명

#### 1. 전체 구성 예시

- 예시는 Full Version의 Native Item 입니다.
- <strong><font color="red">각 매체사의 UI/UX에 따라 Native Item의  위치 등 구성요소가 다르게 표현될 수 있습니다.</font></strong>
- <strong><font color="red">매체사 UI에 따라 Native Item의 일부만 사용할 수 있습니다.</font></strong>
- Native Item 관련 API는 컨텐츠에 대한 값만 제공합니다.

![native_item](https://user-images.githubusercontent.com/48506450/55204790-a786db00-5213-11e9-8644-c6ed7ed7817c.png)



#### 2. Native Item 설명

| 이름           | 타입   | 설명                                                         |
| -------------- | ------ | ------------------------------------------------------------ |
| logo           | String | 광고주(브랜드) 및 IP사업자 등의 로고 URL                     |
| name           | String | 광고주 및 IP사업자 등의 명칭                                 |
| title          | String | 콘텐츠 제목                                                  |
| ad_channel     | String | 네이티브 광고 상품 지면에 포스팅 되었음을 표기하는 요소. 사용 여부 (Y, N) |
| ad_identity    | String | logo와 name이 광고임을 표기하는 요소. 사용 여부 (Y, N)       |
| body_copy      | String | 콘텐츠에 대한 포스팅 내용                                    |
| thumbnail      | String | 동영상 재생 전 포스터                                        |
| sub_copy       | String | 콘텐츠 제목의 부제 또는 포스팅 내용외 추가 코멘트            |
| landing_button | String | 랜딩 요소 사용 여부 (Y, N)                                   |



----



## SDK 정보

#### 1. SDK URL

```
http://covi-plat-file.beta.covi.co.kr/player/js/coviplayer.js
```



----



## 설정

#### 1. script 추가

- \<head>…\</head> 안에 스크립트를 추가합니다.

```html
<head>
    <script src="http://covi-plat-file.beta.covi.co.kr/player/js/coviplayer.js"></script>    
</head>
```



#### 2. 옵션 설정

```javascript
var opts = {
    'containerClassName': '부모 요소의 클래스 이름, 클래스의 인덱스',
    'style': 'UI 스타일의 파일명',
    'type': 'dev',
    'pcode': '매체사 코드',
    'category' : '카테고리 코드',
    'videoPlayType': 'autoplay',
    'adIdentifier': adid,
};
```

| 이름               | 타입   | 설명                                                         |
| ------------------ | ------ | ------------------------------------------------------------ |
| containerClassName | String | 임베디드 플레이어를 포함할 부모 요소의 클래스 이름을 지정합니다.<br>, 뒤에는 부모 요소의 클래스 인덱스 값을 지정합니다. 클래스 인덱스 값은 생략가능하며 생략할때는 부모 요소의 첫번째 요소로 지정됩니다.<br><br>'containerClassName': 'video-item,0'<br><br>\<ul><br>    \<li class="<font color="blue">video-item</font>">…\</li><br>    \<li class="video-item">…\</li><br>…<br>\</ul> |
| style              | String | UI 스타일의 파일명을 지정합니다.<br><strong>** 파일명은 담당자에게 문의하세요. **</strong> |
| type               | String | 2가지 타입을 지원합니다.<br><font color="blue">dev</font> - 개발버전<br><font color="blue">prod</font> - 운영버전. 개발버전 테스트 완료 후 검토 절차를 걸쳐 승인 후 사용해야 합니다. |
| pcode              | String | 매체사 코드 값을 지정합니다.<br><strong>** 매체사 코드 값은 담당자에게 문의하세요. **</strong> |
| category           | String | 매체사의 카테고리 코드 값을 지정합니다.                      |
| videoPlayType      | String | video 플레이 타입을 지정합니다.<br><font color="blue">autoplay</font> - 자동플레이<br><font color="blue">manualplay</font> - 수동플레이 |
| adIdentifier       | String | 광고식별자 값을 지정합니다.<br><font color="blue">adid</font> - aos 기기 광고식별자<br><font color="blue">idfa</font> - ios 기기 광고식별자 |
| gender       | String | 사용자 성별 값을 지정합니다.<br><font color="blue">M</font> - 남성<br><font color="blue">F</font> - 여성 |
| age       | Number | 사용자 연령 값을 지정합니다.|



#### 3. 이벤트 핸들러 설정

```javascript
var eventHandler = function(event) {
    switch (event) {
        // 비디오 재생이 일시중지되었을 때 호출됩니다.
        case 'PLAYER_VIDEO_PAUSE':
            break;

        // 비디오 재생이 완료되었을 때 호출됩니다.
        case 'PLAYER_VIDEO_ENDED':
            break;

        // 광고 서버에 광고가 없을 때 호출됩니다.
        case 'PLAYER_NO_ADS':
            break;
    }    
};
```

| 이벤트명 | 설명                                        |
| ------------------------ | ------------------------------------------- |
| PLAYER_VIDEO_PAUSE | 비디오 재생이 일시중지되었을 때 호출됩니다. |
| PLAYER_VIDEO_ENDED | 비디오 재생이 완료되었을 때 호출됩니다. |
| PLAYER_NO_ADS | 광고 서버에 광고가 없을 때 호출됩니다. |


#### 4. SDK 실행

```javascript
// 플레이어 실행시 발생하는 오류 처리부분입니다.
document.addEventListener('CoviPlayerException', function (e) {
    var obj = e.detail;
    console.log(obj.code + ': "' + obj.message + '"');
}, false);

// 플레이어 실행
var coviplayer = new CoviPlayer(opts, eventHandler);
coviplayer.run();
```



----



## API

#### <font color="blue">runCoviplayer</font>

```javascript
function runCoviplayer() {
    return;
}
```

- 설명 : <strong>SDK를 실행하기 위한 최초 진입점</strong>
- 인자 : coviConfig (COVI Player 설정 객체)
- 반환값 : 없음



#### 사용 예시
```javascript
// coviConfig 설정 (adIdentifier, gender, age)
const coviConfig = {
    adIdentifier: 'abcd1234-1234-1234-1234-abcdef123456',
    gender: 'M',
    age: 35
}

// 1. coviConfig를 인자로 전달
runCoviplayer(coviConfig);

// 2. 전달할 정보 없음
runCoviplayer();

// 3. 문자열로 adid만 전달 (단순 호출 방식)
runCoviplayer('abcd1234-1234-1234-1234-abcdef123456');
```


----


#### <font color="blue">disposeCoviplayers</font>

```javascript
function disposeCoviplayers() {
    return;
}
```

- 설명 : <strong>COVI Player 인스턴스 정리</strong>
- 인자 : 없음
- 반환값 : 없음


----




## 오류 반환

```javascript
// 플레이어 실행시 발생하는 오류 처리부분입니다.
document.addEventListener('CoviPlayerException', function (e) {
    var obj = e.detail;
    console.log(obj.code + ': "' + obj.message + '"');
}, false);
```



## 오류 코드 목록

#### E001

| message  | type 값이 정의되지 않았습니다.             |
| -------- | ------------------------------------------ |
| 원인     | 옵션 설정시 type에 대한 정보가 누락된 경우 |
| 해결방법 | 옵션 설정시 type 정보 추가                 |

```javascript
var opts = {
    ...
    'type': 'dev',
    ...
};
```



#### E002

| message  | pcode 값이 정의되지 않았습니다.             |
| -------- | ------------------------------------------- |
| 원인     | 옵션 설정시 pcode에 대한 정보가 누락된 경우 |
| 해결방법 | 옵션 설정시 pcode 정보 추가                 |

```javascript
var opts = {
    ...
    'pcode': '매체사 코드',
    ...
};
```



#### E003

| message  | 매체사 정보가 올바르지 않습니다. 담당자에게 문의해 보세요. |
| -------- | ---------------------------------------------------------- |
| 원인     | 컨텐츠 서버에 매체사 정보가 등록되지 않았을 경우           |
| 해결방법 | 담당자에게 문의해서 매체사 코드 확인 후 pcode에 적용       |



#### E004

| message  | category 값이 정의되지 않았습니다.                    |
| -------- | ----------------------------------------------------- |
| 원인     | 옵션 설정시 매체사 category에 대한 정보가 누락된 경우 |
| 해결방법 | 옵션 설정시 매체사 category 정보 추가                 |

```javascript
var opts = {
    ...
    'category': '매체사 카테고리 코드,',
    ...
};
```



#### E010

| message  | containerClassName 값이 정의되지 않았습니다.                 |
| -------- | ------------------------------------------------------------ |
| 원인     | 임베디드 플레이어를 포함할 부모 요소의 클래스 이름이 누락되었거나 요소가 존재하지 않을때 |
| 해결방법 | 임베디드 플레이어를 포함할 부모 요소의 클래스 이름을 지정    |

```javascript
var opts = {
    ...
    'containerClassName': '부모 요소의 클래스 이름, 클래스의 인덱스',
    ...
};
```



#### E100

| message  | 현재 진행중인 컨텐츠가 없습니다.      |
| -------- | ------------------------------------- |
| 원인     | 현재 진행중인 컨텐츠 소재가 없을 경우 |
| 해결방법 | 담당자에게 문의                       |


