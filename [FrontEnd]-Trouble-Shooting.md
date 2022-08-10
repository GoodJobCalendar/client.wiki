### 1) 날짜가 undefined 되는 문제

→ 상황 : PC 에서는 잘 보이던 요일 부분이
아이폰 모바일 웹 환경에서 undefined로 표시되는 문제

→ 해결 : 날짜와 요일 함수를 분리하여 코드개선을 함으로써 모바일에서도 정상적으로도 요일이 표시되게 함.

```javascript
  function getDate(whatDay) {
    const week = [
      "일요일",
      "월요일",
      "화요일",
      "수요일",
      "목요일",
      "금요일",
      "토요일",
    ];
    const dayOfWeek = week[new Date(whatDay).getDay()];
    return dayOfWeek;
  }

  const list =
    monthList &&
    monthList?.map((value, idx) => (
      <ScheduleListWrap key={idx}>
        {value[1]?.map((content, idx) => (
          <Fragment key={idx}>
            {idx === 0 && (
              <DayFlex>
                <Day>
                  {idx === 0 && fullDate(value[0])}
                  {idx === 0 &&
                    getDate(
                      `20${value[0].substr(0, 2)}-${value[0].substr(2,2)}-${value[0].substr(4, 2)}`
                    )}
                </Day>
```
### 2) 캘린더 라이브러리 문제

→ 상황 : ui 변경이나 이벤트 생성이 번거롭고 불필요한 기능을 제거해야하는 점에서 기존 라이브러리에서 불편함을 느낌

→ 해결 : 라이브러리 없이 직접 캘린더를 구현하여 필요한 기능들만 사용하고 ui도 자유롭게 변경

### 3) 서버 배포 문제

→ 상황 : s3 사용 시 빌드와 배포를 반복해야 하는 불편함을 느낌

→ 해결 : CICD 환경의 필요성을 느끼고 Vercel을 통해 Github을 연결하여 즉시 빌드를 실행하고 배포함.

### 4) 데이터 조회 문제

→ 상황 : 일정 조회 시 처음 한번만 정상적으로 값이 불러와지고 이후에는 TypeError등의 에러가 발생

→ 해결 : initialState 값이 없음이 원인임을 알고 초기값을 설정해줌으로써 해결

```javascript
const initialState = {
  month: {
    220830: [
      {
        color: 0,
        companyName: "현대오토에버㈜",
        coverImage: 0,
        date: "2121-12-31 15:00:00",
        memo: null,
        place: "서울 강남구",
        postingId: 2406,
        scheduleId: 0,
        sticker: 0,
        title: "App개발 경력 채용",
        type: "auto",
      },
    ],
  },
}
```
