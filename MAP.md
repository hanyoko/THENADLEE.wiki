# 🌏 지도 구현 - 수정 중
<br/>
 
# 🚩 각 여행지 별 메인 지도
<br/>

|[제주도]|[싱가포르]|
|:--:|:--:|
|<img src='https://github.com/hanyoko/THENADLEE/assets/119985173/3aee0378-fcae-46c9-b31f-dde11c4d71af'>|<img src='https://github.com/hanyoko/THENADLEE/assets/119985173/1068a042-dd28-48bf-ab1d-e9b328556f87'>|

|[하얼빈]|[밴쿠버]|
|:--:|:--:|
|<img src='https://github.com/hanyoko/THENADLEE/assets/119985173/5cf22319-04ad-4e44-99c5-1cf0d57735b1'>|<img src='https://github.com/hanyoko/THENADLEE/assets/119985173/4c7809a5-d408-44ee-a41d-2800f6aeb844'>|

|[여행지 별 데이터베이스]|
|:--:|
|<img src='https://github.com/hanyoko/THENADLEE/assets/119985173/2b3e5f15-6194-437e-a608-95fbfef2ad08'>|
<br/>

```js
[App.js]
...
<Route path="/map/:places" element={<Map/>}/>
...

[FindPlace.js]
...
<Link to="/map/Jeju"><button>일정만들기</button></Link>
...
```
> - URL 의 `params` 를 `:xxxxx` 의 형식으로 설정했습니다.
> - `:places` 라는 `params` 가 생성되었고, 여행지를 선택했을 때 각 여행지의 `params` 를 `:places`에 담을 것입니다.
<br/>

## 여행지 이름 불러오기

```js

[LeftControlbar.js]
...
  <div id="korCityname">{place.kor_cityname}</div>
  <div id="engCityname">{place.cityname}</div>
...
> - 위에서 설명한 params의 값에 맞는 데이터베이스에서 나라이름을 가져와 각 `div` 출력해줍니다.
<br/>

## 오늘의 날씨 나타내기

```js
[Weather.js]

.
.
.
function Weather({ setCold, cityname }) {

  const url = `${api.base}weather?q=${cityname}&appid=${api.key}`;
  const [weather, setWeather] = useState("");

  // 날씨 가져오기
  useEffect(()=>{
        console.log(url)
      axios.get(url).then((responseData) => {
        const data = responseData.data;
        setWeather({
          id: data.weather[0].id,
          temperature: data.main.temp,
          main: data.weather[0].main,
          loading: false,
        });
      });
  },[])
.
.
.
<div className="weatherBox">
        <Temperature>{(weather.temperature - 273.15).toFixed(2)}℃</Temperature>
        <h2>{weather.main}</h2>
</div>
.
.
.
```
> - 각 여행지의 현재 날씨를 출력하고 싶어서 `Weather API`를 사용했습니다.
> - 여행지의 이름을 담아줘야 해서 `cityname` 데이터베이스에서 가져와 `API`에 담아주었습니다.
> - 날씨를 나타낼 때, 렌더링되는 순간의 날씨를 출력하기 위해서 컴포넌트가 렌더링 될 때마다 특정 작업을 실행해주는 `useEffect()`를 사용했습니다.
> - 처음 작업했을 때는 `useEffect`를 사용하지 않고 코드를 짰는데 하루만에 `API`가 **OVER** 되어 `API 값`이 **차단되는 현상**이 생겼습니다.
> - `API`의 특성상 횟수의 **제한**이 있기 때문에 **렌더링을 최소화** 하기 위해서 `useEffect()` 를 사용해 날씨 값을 담아주었고, 컴포넌트가 화면에 가장 처음 렌더링 될 때 한번만 실행시키기 위해 `deps` 위치에 **빈 배열**을 담아주었습니다 !
<br/>

## 오늘의 날짜 나타내기

```js
[Weather.js]

.
.
.
// 날짜 가져오기
  const dateBuilder = (d) => {
    let months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun",
      "Jul",
      "Aug",
      "Sep",
      "Oct",
      "Nov",
      "Dec",
    ];
    // sunday 먼저..!!
    let days = ["Sun", "Mon", "Tue", "Wed", "Tur", "Fri", "Sat"];

    let day = days[d.getDay()];
    let month = months[d.getMonth()];
    let year = d.getFullYear();
    let date = d.getDate();

    return `${day} ${date} ${month} ${year}`;
  };
.
.
.
<div className="locationBox"> 
        <DateDiv> {dateBuilder(new Date())} </DateDiv>
</div>
.
.
.

```
> - 날짜를 나타내기 위해서 월(`months`) 변수에 배열을 담아 각 월을 담아주었습니다.
> - 요일을 나타내기 위해서 요일(`days`) 변수에 배열을 담아 각 요일을 담아주었는데, 처음에는 Mon 부터 담았는데 제대로 출력이 되지 않았습니다. 다시 작업해보았는데 일요일(Sun)부터 담아주니 정상적으로 출력되었습니다 .. !
> - `new Date()`를 이용해서 오늘의 날짜를 출력해줍니다.
<br/>

---
<br/>

# 📖 여행기
<br/>

## 여행기 1
![여행기 1](https://github.com/hanyoko/THENADLEE/assets/119985173/0331fbbf-b1c7-489c-8b2c-df13b68fa0de)

## 여행기 2
![여행기 2](https://github.com/hanyoko/THENADLEE/assets/119985173/768631f5-ac68-48b2-8722-4e78a5bfdfce)

## 여행기 3
![여행기 3](https://github.com/hanyoko/THENADLEE/assets/119985173/de6d81d5-27af-4f4b-89e0-0df0f5c8ad69)

```js

.
.
.
// 주소는 데이터베이스에서 받아올 예정 .
const Blogpopup = ({setBlog,place}) => {
    const [url,seturl] = useState(place.blog1)
    function BlogPost(post){seturl(post)}
.
.
.
~ onClick={()=>BlogPost(place.blog1)}> 
                           // blog2, blog3
.
.
.

```
> - `place` 의 값에 맞는 블로그의 주소를 데이터베이스에서 가져옵니다.
> - 주소를 `useState` 로 상태관리를 해주면서 여행기를 열었을 때는 첫번째 블로그를 가져오도록 `useState(place.blog1)` 에 `[url, seturl]` 을 담았습니다.
> - 각 여행지마다 총 3개의 블로그 주소를 데이터베이스에 담아두었고, 사진에서 볼 수 있듯이 **각 버튼을 클릭했을 때** 블로그가 변경되도록 `onClick` 에 blog1, 2, 3을 걸었습니다.
<br/>

---
<br/>

# 💡 여행 Tip
![여행 팁 1](https://github.com/hanyoko/THENADLEE/assets/119985173/f37592f0-ec17-4601-8eb7-4d44ca4ade9f)

```js

const [startDate, setStartDate] = useState(null);
const [endDate,setEndDate] =useState(null);
.
.
.
 //캘린더 날짜 상태관리
     const [ dates , setDates ] = useState({
        start:"",    
        end: ""
    })
    //시작날짜와 끝날짜 셋
    const hideDateDiv = (start,end) => {
        if(start && end){
           setDates({
            start: start,
            end: end
           })
        }else{
            return;
        }
    }
    const term = (dates.start && dates.end) ? <p name='start'>{dates.start}~{dates.end}</p>:<></>
.
.
.
return (
 .
 .
 .
 {term}
 .
 .
 .
)

```
> - `Calendar` 를 이용해서 여행 날짜를 정하면, 여행 일정 시기에 맞는 여행 Tip을 출력합니다.
> - `Calendar API`를 사용해서 만들어진 달력을 활용해, 여행 시작 날짜와 여행이 끝나는 날짜를 `useState()` 상태 관리에 담아줍니다.
> - 그리고 정해진 날짜를 아래의 **장소전체삭제** 버튼 아래에 출력되도록 구현했습니다.
<br/>

_**아래의 폴더를 열어, 각 월에 출력되는 여행 Tip을 확인해볼 수 있습니다.**_
<br/>

<details><summary>여행 Tip</summary>

## 여행 Tip 2
![여행 팁 2](https://github.com/hanyoko/THENADLEE/assets/119985173/f8d3b518-cdf6-432d-9a26-960b6a420c46)

## 여행 Tip 3
![여행 팁 3](https://github.com/hanyoko/THENADLEE/assets/119985173/0b28623e-b460-4877-b916-13903475ae29)

## 여행 Tip 4
![여행 팁 4](https://github.com/hanyoko/THENADLEE/assets/119985173/32357a09-2afd-4cd2-bdb8-23982d818ffb)

## 여행 Tip 5
![여행 팁 5](https://github.com/hanyoko/THENADLEE/assets/119985173/7352599c-7dc9-4d20-88c1-79b446a68916)

## 여행 Tip 6
![여행 팁 6](https://github.com/hanyoko/THENADLEE/assets/119985173/4e9e7262-848d-4c30-93df-8a533cea908b)

## 여행 Tip 7
![여행 팁 7](https://github.com/hanyoko/THENADLEE/assets/119985173/b0cdc916-ccac-41a8-b643-55e5ad60a7e9)

</details>
<br/>
<br/>

```js

.
.
.
const monthInfo =Number(dates.start.slice(5,7));
.
.
.
let strArr = [];
    for (let Key in data[0]) {
        if(data[0].hasOwnProperty(Key)) {
            strArr.push(data[0][Key]);
        }
    }

const recommend = strArr.filter((str,index)=>index == monthInfo-1)
.
.
.
{recommend.length > 0 && <MonthDesc recommenddesc={recommend}/>}
.
.
.
const MonthDesc = ({recommenddesc}) => {
    return (
        <>
            <div className='descdiv'>
                <h4 className='titleh4'>여행 tip</h4>
                <p>{recommenddesc}</p>
            </div>
        </>
    );
};
.
.
.

```
> - 빈 배열을 `strArr` 이라는 변수에 담아주고, `for 문`을 돌려서 출력된 값을 변수에 `push` 했습니다. 그리고 `recommend` 변수에 `filter` 된 값을 담아 여행기간의 값을 출력합니다.
> - 만들어져있는 `Calendar`에서 선택된 여행 기간에 해당하는 값을 데이터베이스에서 가져와서 여행 Tip을 출력되도록 구현했습니다.
<br/>

## 여행 Tip `console`
![여행 팁 console](https://github.com/hanyoko/THENADLEE/assets/119985173/fc13cf3c-64b4-405b-a2a7-fa9be38bd670)
> - 서버 파일에서 서버가 작동 중일 때, 여행지의 여행기간을 선택하면 여행지에 담겨있는 여행 Tip 데이터베이스를 확인할 수 있는 `console` 창 입니다.
<br/>

---
<br/>

# 🗺 메인 지도

![메인 지도](https://github.com/hanyoko/THENADLEE/assets/119985173/4c7809a5-d408-44ee-a41d-2800f6aeb844)

```js

...
const containerStyle = {
  width: '100%',
  height: '100vh',
};

//google map library
const libs = ['places', 'visualization', 'drawing', 'geometry'];

//CreateSchedule

const CreateSchedule = ({place}) => {
  const center = useMemo(() => ({ lat: place.city_lat, lng: place.city_lng }), []);

//맵구현
  const { isLoaded } = useJsApiLoader({
    googleMapsApiKey: "API 값",
    libraries: libs
  });
if (!isLoaded) return <Skeleton/>;
return (
<>
    <GoogleMap
        zoom={place.zoom}
        options={options}
        libraries={libs}
        center={center}
        mapContainerClassName="map-container"
        mapContainerStyle={containerStyle}
        onLoad={map=>setMaps(map)}
        >
    </GoogleMap>
</>
)
...

```
> - 메인지도는 `Google Map` 으로 정했습니다. 국내에도 `지도 API`가 있지만, 해외 관광지를 입력하기에는 `Google Map` 이 더 알맞다고 생각했습니다.
> - 구글맵 `API KEY`에 담긴 library를 불러주고, `useJsApiLoader`에 지도와 라이브러리를 담아둔 변수`{ isLoad }`를 만들었습니다.
> - 지도값이 유효하다면, 선택한 여행지의 위도(lat)와 경도(lng)를 데이터베이스에서 가져오고 설정해둔 좌표로 지도의 `center`가 설정됩니다.
> - 지도 `container`의 스타일은 따로 `CSS` 파일에 설정하지 않고, 함수 바깥에 변수로 만들어둔 후에 `mapContainerStyle={containerStyle}` `return` 값 안에서 담아주었습니다.
> - **여행지 - 밴쿠버**를 클릭했을 때의 사진입니다. 현재의 날짜, 날씨 그리고 밴쿠버의 좌표값이 출력된 것을 확인할 수 있습니다.
<br/>

## 구글 기본 설명창
![구글 기본 설명창](https://github.com/hanyoko/THENADLEE/assets/119985173/4366cf89-26b9-4af3-87eb-3d4a18cd1c26)
> - 구글맵 내에 생성되어있는 마커를 클릭하면 기본적인 설명창이 띄워집니다.
> - 이것보다는 관광지를 추가했을 때 장소의 이름이 생성되도록 구현하고싶었습니다.
<br/>

## 마우스 드래그
![마우스 드래그](https://github.com/hanyoko/THENADLEE/assets/119985173/6f57cfd5-42a3-414c-9991-14623c6f514e)
```js

.
.
.
// 1.액션 타입
const SET_ENTERED = "SET_ENTERED" ;
const SET_LEAVED = "SET_LEAVED" ;

//2.액션 생성함수
export const setENTER = (lat,lng)=>({
    type:SET_ENTERED,
    lat,
    lng
})

export const setLEAVE = () =>({
    type:SET_LEAVED
})


//3.초기값 생성
export const initialState = {
    lat:"",
    lng:"",
}

// 4.리듀서 생성
export default function Marker(state=initialState,action){
    switch(action.type){
        case SET_ENTERED:
            return{
                lat:action.lat,
                lng:action.lng
            }
        case SET_LEAVED:
            return{
                lat:"",
                lng:"",
            }
        default:
            return state;
    }
}
.
.
.
export async function markerFetch(places){
    const response = await axios.get(`${API_URL}/marker/${places}`);
    return response.data
  }
.
.
.
const[map,setMaps]=useState(/**@type google.maps.Map*/(null)) //google map 상태관리.
.
.
.
const onMouseEnter = (lat,lng)=>{
        dispatch(setENTER(lat,lng))
        map.panTo({lat,lng})
    }
.
.
.

```
> - 마우스를 관광지 목록 중 하나의 관광지에 올렸을 때, 지도가 해당 관광지의 좌표로 이동됩니다.
> - `useState`에 담긴 `map`의 상태관리에 `panTo`를 사용할 수 있도록 `@type` 을 작성해주었고, `map` 변수에 `panTo`의 기능을 사용해서 데이터베이스에서 가져온 좌표값에 따라 지도가 이동되도록 구현했습니다.
> - 또한, 선택된 관광지의 좌표값으로 이동되는 것과 함께 해당 좌표에 `Marker`가 찍히도록 구현했습니다. 
> - 관광지마다 추천 여행 시간을 데이터베이스에 입력해두어, 선택된 관광지의 여행시간이 **총 여행 시간**에 입력됩니다.
> - 선택한 관광지의 갯수가 늘어난다면 여행시간이 자동으로 더해집니다.
> - 여행 시간은 해당 관광지에서 머무르기에 적당한 시간으로 데이터베이스에 입력해두었습니다.
<br/>

## 관광지 추가
![관광지 추가](https://github.com/hanyoko/THENADLEE/assets/119985173/c906426f-6078-4c54-a9d9-ed738f7e228a)

```js
[관광지 추가]

.
.
.
const AddSpot = ({spotname,nation, p_lat, p_lng , img,  time ,map}) => {
    const adds = useSelector(state=>state.add.right)

    // const [deleteArr, setDeleteArr ] = useState(spotname) ; 
    const dispatch = useDispatch() ;
    const onclick= ()=>{

        dispatch(setLeft(spotname,nation,p_lat,p_lng,img,time));
        
        // +시 배열에서 삭제
    }

    const onMouseEnter = (lat,lng)=>{
        dispatch(setENTER(lat,lng))
        map.panTo({lat,lng})
    }
.
.
.
export const setRight = (spotname,nation,lat,lng,img,time) => ({
    type: SET_RIGHT,
    add:{
        spot_name : spotname,
        Nation: nation,
        spot_lat : lat,
        spot_lng : lng,
        img_url : img,
        time : time
    }
})

export const setLeft = (spotname,nation,lat,lng,img,time)=>({
    type:SET_LEFT,    
    add:{
        spotname,
        nation,
        lat,
        lng,
        img,
        time
    }
})
.
.
.
export function adds(state=initialState,action){
    switch(action.type){
        case SET_RIGHT:
            // x 버튼 클릭 ,,왼쪽
            const leftadds = state.left.filter(left=> left.spotname !== action.add.spot_name)
            return{
                ...state,
                left: leftadds,
                right: state.right.concat(action.add)
            }
        case SET_LEFT:
            //플러스버튼클릭
            const rightadds = state.right.filter(right=> right.spot_name !== action.add.spotname)
            console.log(action.add.spotname)
            return{
                ...state,
                left: state.left.concat(action.add),
                right: rightadds
            } ;
.
.
.

```
> - `useSelector`를 사용해서 `store state`에 데이터를 등록해주고, 액션 함수를 실행해서 `store`에 변경된 `state`값을 저장하기 위해서 `useDispatch` 라는 리액트 훅을 사용하여 액션을 실행시켰습니다.
> - 미리 만들어 둔 `add` 라는 `module` 을 가져와서 사용했습니다.
> - 오른쪽 바에 생성된 관광지 목록에서 원하는 관광지를 추가할 수 있습니다.
> - 관광지를 추가한다면 왼쪽에 선택된 `li` 데이터 카드가 넘어가면서 배열이 생성됩니다.
> - 추가한 **순서대로** 관광지에 **노란색 선**이 생성됩니다. 
<br/>

```js
[관광지 이름 출력창]

.
.
.
const infoStyle = {
    background: 'white',
    textAlign: 'center',
    width: '100px',
    height: '10px',
    fontSize: '5px'
  }
.
.
.
<InfoWindow
    onLoad={onLoad}
    position={{lat:d.lat, lng:d.lng}}
    options={{
    pixelOffset: new window.google.maps.Size(
            0,-47
        )
    }}
>
    <div style={infoStyle}>
        <h2>{`${d.spotname}`}</h2>
    </div>
</InfoWindow>
.
.
.

```
> - 지도 상에 관광지가 추가되었을 때, 하얀 박스 형태 안에 관광지명이 출력되도록 구현했습니다.
> - 하얀 박스에서 `X`를 클릭하면 관광지명 박스가 사라집니다.
<br/>

## 추천 일정

|[제주도]|[싱가포르]|
|:--:|:--:|
|<img src='https://github.com/hanyoko/THENADLEE/assets/119985173/b2c0db12-cdb9-4cdb-aab3-3e4471f28d65'>|<img src='https://github.com/hanyoko/THENADLEE/assets/119985173/324af89f-7c94-4a2b-ab04-7b06fe9cce48'>|

|[하얼빈]|[밴쿠버]|
|:--:|:--:|
|<img src='https://github.com/hanyoko/THENADLEE/assets/119985173/87963db5-d409-44fd-9fc3-b21e761f765d'>|<img src='https://github.com/hanyoko/THENADLEE/assets/119985173/a01c8242-5e27-4782-93f7-4abb090e22c4'>|
<br/>

```js
[Map.js]

...
const Map = () => {
    html2canvas(document.querySelector(".map-container")).then(canvas=>{
        document.querySelector(".map-container").appendChild(canvas);
    })
    const [blog,setBlog] = useState(false)
    const [recommend,setRecommend] = useState(false)
    const {places} = useParams()
    const state = useAsync(()=>productFetch(places),[]);
    const {loading,error,data} = state;
    if (loading) return <div>로딩중</div>
    if (error) return <div>에러발생</div>
    if (!data) return null
    const [place] = data;   
    return (
        <div style={{display:"flex"}} className="map">
            <MultiButton setBlog={setBlog} setRecommend={setRecommend}/>
            {blog && <Blogpopup setBlog={setBlog} place={place}/>}
            {recommend && <Recommend setRecommend={setRecommend} place={place}/>}
            <CreateSchedule place={place}/>
        </div>
    );
};
...

```

```js
[Multibutton.js]
.
.
.
const MultiButton = ({setBlog,setRecommend}) => {
.
.
.
<a href='#' onClick={()=>setBlog(true)}>여행기</a>
<a href='#' onClick={()=>setRecommend(true)}>추천일정</a>
.
.
.
```
> - `{places}` 를 `useParams()`에 담는 변수로 설정하고 선택된 값에 맞는 값을 데이터베이스에서 가져옵니다.
> - DB에 담긴 Jeju / Singapore / Harbin / Vancouver 중, 각 값에 맞는 **lag / lng(좌표값)**, **zoom**, **한국어 나라이름**, **블로그** 그리고 **여행 Tip**이 지도에 나타나도록 구현했습니다.
> - [Map.js]에서 `useState()` 에 blog와 recommend를 `useState(false)` 상태관리에 담아주고, 배열이나 객체의 속성을 해체하여 그 값을 개별 변수로 담을수 있게 하는 구조분해할당을 이용해서 [MultiControl.js]에서 `setBlog`와 `setRecommend`의 값을 가져옵니다. 그 값을 여행기(`setBlog(true)`)와 추천일정(`setRecommend(true)`)에 불러줍니다.
<br/>

## 추천 일정 추가 
|[제주도]|[싱가포르]|
|:--:|:--:|
|<img src='https://github.com/hanyoko/THENADLEE/assets/119985173/5c540f80-12a2-40d6-967f-abfa52d28e01'>|<img src='https://github.com/hanyoko/THENADLEE/assets/119985173/5d555932-0a79-4a66-95dc-b2ac574ba2f1'>|

|[하얼빈]|[밴쿠버]|
|:--:|:--:|
|<img src='https://github.com/hanyoko/THENADLEE/assets/119985173/7ed64061-85c6-49f5-a346-b7783248a0a6'>|<img src='https://github.com/hanyoko/THENADLEE/assets/119985173/71d3f85e-c8a4-474e-ab84-86a74aaff901'>|
<br/>

```js

...
export async function recommendFetch(places){
    const response = await axios.get(`${API_URL}/recommend/${places}`);
    return response.data
  }
...

.
.
.
case SET_LEFTALL:
            //추천장소 모두추가
            // 오른쪽배열에서 왼쪽값들을 제외시킨값
            // 조건으로줄 새로운 배열값만들기
            let spotname = action.add.map(left=>left.spotname)
            //right에 필터를 주고 spotname과  right의spot_name 이 일치하지않는값을 반환 
            let newarr=state.right.filter(list=> spotname.indexOf(list.spot_name)===-1)
            return{
                ...state,
                right:newarr,
                left:action.add
            };
case SET_RESET:
            // 전체 삭제
            return{
                ...state,
                left:[],
                right:[...state.left]
            }
.
.
.

```
> - 추천 일정 팝업에서 모두 선택 버튼을 누른다면, 모든 추천 관광지가 왼쪽의 배열에 추가되고 **추천 여행 시간**이 입력됩니다.
> - 무조건적으로 모두 선택해야하는 것은 아니며, 원하지 않는 관광지는 클릭해서 배열에서 **제외**시킬 수 있습니다.
> - 장소전체삭제 버튼을 누르면 추가되었던 배열이 모두 삭제되어 **빈배열**이 되도록 구현했습니다.
<br/>

## 순서 변경
![순서 변경](https://github.com/hanyoko/THENADLEE/assets/119985173/8b04b23a-be32-40e9-8225-c371c5f49f84)
```js

...
case SET_TOP:
            return{
                ...state,
                left:action.arr
            }
case SET_DOWN:
            return{
                ...state,
                left:action.arr
            }

...

...
const AddTurning = ({adds,uparr,downarr,index}) => {
    const dispatch = useDispatch() ;
    const onclick= ()=>{
        dispatch(setRight(adds.spotname,adds.nation,adds.lat,adds.lng ,adds.img,adds.time));
    }
    return (
.
.
.
                    <div className='AddTurning_contents_p_right'>
                        <div><span onClick={onclick}><FaTrash/></span></div>
                    </div>
                </div>
                <div className='AddTurning_contents_arrow'>
                    <AiFillCaretUp onClick={()=>uparr(index)}/>
                    <AiFillCaretDown onClick={()=>downarr(index)}/>
                </div>
            </li>
    );
};
...

```
> - 변경하고자 하는 관광지의 버튼에 마우스를 가져가면 `hover` 된 상태의 버튼을 확인할 수 있습니다.
> - ▲ 버튼을 누르면 배열이 하나 **올라가게** 됩니다.
> - ▼ 버튼을 누르면 배열이 하나 **내려가게** 됩니다.
> - 배열의 순서가 변경됨에 따라, 처음에 배열 순서에 맞게 생성되었던 노란색 선도 변경됩니다.
<br/> 

## 순서 변경 완료
![순서 변경 완료](https://github.com/hanyoko/THENADLEE/assets/119985173/831fb61f-84cd-4465-84cb-45aab8d6482b)
> - Vancouver의 UBC 배열의 순서가 위로 변경된 상태입니다.
> - 배열의 순서에 맞게 변경된 노란색 선도 확인할 수 있습니다.
<br/>

## 순서 삭제
![순서 삭제](https://github.com/hanyoko/THENADLEE/assets/119985173/6f118a7e-bd33-4a2b-885e-79fad4d02086)
> - **스탠리 파크**를 지운 상태입니다.
> - 휴지통 모양의 버튼을 누르면 배열에서 삭제 됩니다.
> - 왼쪽 선택목록과 지도의 노란색 선도 삭제된 것을 확인할 수 있습니다.
<br/>

---
<br/>

# 🖌 Drawing Manager
```js

.
.
.
{state_places.map((d,index)=><Marker
        key={index}
        onLoad = {onLoad}
        position={{lat:d.lat, lng:d.lng}}
        options={{
          width: '30px',
          height: '30px',
          icon: '../imgs/marker.gif',
        }}
.
.
.
</Marker>)}
        {Markerposition && <Marker position={{lat:Markerposition.lat, lng:Markerposition.lng}}/>}
.
.
.
.
.
.
 const onLoad = (marker,polyline,drawingManager) => {
    // console.log("marker: ", marker);
    // console.log("polyline: ",polyline);
    // console.log("drawingManager: ", drawingManager);
.
.
.
const path = [];
  state_places.forEach(d => {
    let lat = d.lat
    let lng = d.lng
    path.push({lat,lng})
  });

const optionsPolyline = {
    clickable: false,
    draggable: false,
    editable: false,
    visible: true,
    radius: 30000,
    paths:path,
    zIndex: 1
};
  const onPolylineComplete = polyline => {
    console.log(polyline);
  }
.
.
.
<Polyline 
        onLoad={onLoad} 
        path={path} 
        optionsPolyline={optionsPolyline}
        options={{
          strokeColor: 'yellow',
          strokeWeight: 5,
          fillColor: 'yellow',
          fillOpacity: 0.35,
        }}
/>
.
.
.
<DrawingManager 
        onLoad={onLoad}
        onPolygonComplete={onPolylineComplete}
/>
.
.
.

```
<br/>

## 마커
![마커](https://github.com/hanyoko/THENADLEE/assets/119985173/215e6368-75ed-412f-8ea4-80acfd944c65)
> - 지도 상단에 위치한 마커 모양의 버튼을 누르고, 원하는 곳에 마우스 클릭을 하게 되면 해당 좌표에 마커가 찍히게 됩니다.
<br/>

## 선 그리기
![선 그리기](https://github.com/hanyoko/THENADLEE/assets/119985173/9bf9f43e-bcff-44b1-94bf-24318d61eec2)
> - 선 모양의 버튼을 클릭하고 원하는 곳에 클릭을 반복하면, 검정색의 선이 이어집니다.
<br/>

## 네모
![네모](https://github.com/hanyoko/THENADLEE/assets/119985173/7918c818-01fb-4392-a554-fc11dcc0c2d2)
> - 네모 모양의 버튼을 클릭하고 원하는 구역에 클릭 후 드래그하면, 투명한 네모 구역이 설정됩니다.
<br/>

## 원
![동그라미](https://github.com/hanyoko/THENADLEE/assets/119985173/399af287-1e03-4a46-b7ac-a25e1802721f)
> - 원 모양의 버튼을 클릭하고 원하는 구역에 클릭 후 드래그하면, 투명한 원형 구역이 설정됩니다.
<br/>

## 선으로 도형 만들기
![선으로 도형 만들기](https://github.com/hanyoko/THENADLEE/assets/119985173/5cf31e81-e532-44b5-a6a0-6780eadb4a11)
> - 꺾인 선 모양의 버튼을 클릭하고 원하는 곳에 클릭하면, 이어지는 꺾인 선이 생성됩니다.
> - 생성된 선을 개방된 곳 없이 이어주면 도형으로 생성됩니다.
<br/>

---
<br/>

# 🔎 Search Box - 자동완성 기능
![자동완성 기능](https://github.com/hanyoko/THENADLEE/assets/119985173/248e18c1-4e48-4310-afda-f1dd6ed7b995)
```js
.
.
.
    constructor (props) {
      super(props)
  
      this.autocomplete = null
  
      this.onLoad = this.onLoad.bind(this)
      this.onPlaceChanged = this.onPlaceChanged.bind(this)
    }
  
    onLoad (autocomplete) {
      console.log('autocomplete: ', autocomplete)
      this.autocomplete = autocomplete
    }
  
    onPlaceChanged (map) {
      if (this.autocomplete !== null) {
        let serachpoint =  (this.autocomplete.getPlace().geometry.location)
        map.panTo({lat:serachpoint.lat(),lng:serachpoint.lng()})
      } else {
        console.log('Autocomplete is not loaded yet!')
      }
    }
render () {
      const {map} = this.props
      return (
        <Autocomplete
          onLoad={this.onLoad}
          onPlaceChanged={()=>this.onPlaceChanged(map)}
        >
.
.
.
```
> - 자동 완성은 `Maps JavaScript API`에 포함되어 있는 장소 라이브러리의 기능입니다.
> - 자동 완성을 사용하여 애플리케이션에 `Google` 지도 검색창의 검색 전 입력 기능을 제공할 수 있습니다.
> - 웹페이지에 텍스트 입력란을 추가하고 해당 입력란의 문자 입력을 모니터링합니다. 
> - 사용자가 텍스트를 입력함에 따라 자동 완성이 드롭다운 선택 목록 형식으로 장소 예상 검색어를 반환합니다. 
> - 사용자가 목록에서 장소를 선택하면 장소에 대한 정보가 자동 완성 객체에 반환되며 애플리케이션에서 정보를 가져올 수 있습니다.
> - 또한, `Search Box` 기능에 `panTo` 기능을 활용하여 검색된 지역을 클릭하면 해당 지역으로 지도가 움직이도록 구현했습니다.
<br/>

## 자동 완성 이동
![자동완성 이동](https://github.com/hanyoko/THENADLEE/assets/119985173/5f8b005a-4127-4617-bb31-dec77e426f8b)
> - 검색했던 휘슬러로 이동된 상태입니다.
<br/>

---
<br/>

# 📝 Footer
> - `Google Map` 에서 제공되는 기능입니다. 
<br/>

## 단축키
![Footer 단축키](https://github.com/hanyoko/THENADLEE/assets/119985173/32b96ae7-eb86-4c00-86c1-58d8e16b03cb)
> - 지도를 사용하기 위한 간단한 단축키 기능을 볼 수 있습니다.
<br/>

## 이용약관
![Footer 이용약관](https://github.com/hanyoko/THENADLEE/assets/119985173/6a41b373-463a-457d-b011-6a2415c068c2)
> - `Google Map`의 이용약관을 확인할 수 있고, `Google Map`에 대한 설명을 참고할 수 있습니다. 
<br/>