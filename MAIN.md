# 🖥 메인 페이지
<br/>
 
## 메인화면
![메인화면](https://github.com/hanyoko/THENADLEE/assets/119985173/407235c4-9415-4f98-b4ef-f7cda9d7253e)
> - **메뉴는 여행지 / 이용방법 / 로그인으로 구성되어 있습니다.**

```js
[MainTop.js]

<div id="startbutton">
	<a onClick={moveto} className="mainstartbutton">시작하기</a>
</div>

[Main.js]

function moveto(e){
        e.preventDefault()
        document.querySelector(".FindPlaceP").scrollIntoView({behavior:'smooth'})
    }
```

> - **`moveto 함수` 를 만들어 시작하기에 `<a onClick={moveto}>` 를 걸어주었고, 시작하기를 클릭했을 때(`onClick`), 여행지로 바로 이동하도록 했습니다.**
> - **`behavior: 'smooth'` 을 사용해서 부드럽게 화면이 스크롤 되도록 구현했습니다.**
<br/>
 
## 메인 영상

|[1]|[2]|[3]|
|:--:|:--:|:--:|
|<img src='https://github.com/hanyoko/THENADLEE/assets/119985173/fa871fe9-30dc-4abd-9a52-ead07e438dbd'>|<img src='https://github.com/hanyoko/THENADLEE/assets/119985173/55387d05-acfb-4a98-85cb-7e86cb7e1649'>|<img src='https://github.com/hanyoko/THENADLEE/assets/119985173/dc56b68e-f799-418e-97bd-6a8a1d50b9e3'>|

```js
<div className='videodiv'>
	<video autoPlay muted loop id="mainVideo">
		<source src="./videos/Newyork.mp4" type="video/mp4"/>
	</video>
</div>
```
> - **메인 화면에서는 영상이 절반이 잘린 상태로 시작화면과 함께 나타나게 되며, 오른쪽으로 드래그하면 영상으로 가득찬 화면을 확인할 수 있는 두가지 모습을 확인할 수 있도록 구현했습니다.**
> - **메인 영상으로는 여행의 생동감을 느낄 수 있는 타임랩스 동영상이 반복재생되도록 구현했습니다.**
<br/>
 
## 메인 설명
![메인 설명](https://github.com/hanyoko/THENADLEE/assets/119985173/480586f8-ed48-4991-874f-8e601f74f47e)
> - **프로젝트의 취지인 여행 일정 플래너에 맞게 원하는 여행지를 설정하고, 여행지의 유명한 장소를 선택한 후에 일정을 생성 및 저장할 수 있습니다.**
<br/>
 
---
<br/>
 
# 🗺 여행지
<br/>
 
## 제주도
![제주도](https://github.com/hanyoko/THENADLEE/assets/119985173/1a8d302d-19e0-480a-aebc-10a550c57e59)

```js
<Link to="/map/Jeju"><button>일정만들기</button></Link>
```

> - **총 네 개의 여행지 중 "제주도" 입니다.**
> - **`Link` 를 활용하여 일정만들기 버튼을 클릭하면 `Jeju`페이지로 넘어가도록 구현했습니다.**
<br/>
 
## 싱가포르
![싱가포르](https://github.com/hanyoko/THENADLEE/assets/119985173/81fb4685-b4f6-40ff-8312-28f4a8b7a632)
```js
<Link to="/map/Singapore"><button>일정만들기</button></Link>
```
> - **총 네 개의 여행지 중 "싱가포르" 입니다.**
> - **`Link` 를 활용하여 일정만들기 버튼을 클릭하면 `/map/Singapore`페이지로 넘어가도록 구현했습니다.**
<br/>
 
## 하얼빈
![하얼빈](https://github.com/hanyoko/THENADLEE/assets/119985173/9cff7a54-2874-44dc-8325-33699f12aeb8)
```js
<Link to="/map/Harbin"><button>일정만들기</button></Link>
```
> - **총 네 개의 여행지 중 "하얼빈" 입니다.**
> - **`Link` 를 활용하여 일정만들기 버튼을 클릭하면 `/map/Harbin`페이지로 넘어가도록 구현했습니다.** 
<br/>
 
## 캐나다
![캐나다](https://github.com/hanyoko/THENADLEE/assets/119985173/4c955c44-9d39-477b-95db-f4984a89ff04)
```js
<Link to="/map/Vancouver"><button>일정만들기</button></Link>
```
> - **총 네 개의 여행지 중 "밴쿠버" 입니다.**
> - **`Link` 를 활용하여 일정만들기 버튼을 클릭하면 `/map/Vancouver`페이지로 넘어가도록 구현했습니다.** 
<br/>

---
<br/>

# 📋 이용 방법
<br/>
  
## 1. 여행지 선택
![여행지 선택](https://github.com/hanyoko/THENADLEE/assets/119985173/ee1985bb-692c-4258-82c5-d864d88e2920)
> - **첫번째, 사용자가 원하는 여행지를 선택하게 됩니다,**
> - **프로젝트 내에는 총 네 개의 여행지가 있습니다.**
<br/>
 
## 2. 일정 확인 및 편집
![일정 확인 및 편집](https://github.com/hanyoko/THENADLEE/assets/119985173/d1db01ba-9334-4691-94d8-f0930ae76669)
> - **두번째, 여행지 선택을 한 후에, 원하는 관광지를 선택하고 거리를 계산해볼 수 있습니다.**
> - **이를 바탕으로 하루에 가능한 일정을 구상해볼 수 있습니다.**
> - **여행지에 대한 블로그를 참고해볼 수도 있습니다.**
<br/>
 
## 3. 장소 선택
![장소 선택](https://github.com/hanyoko/THENADLEE/assets/119985173/7259ce95-0b6f-4f78-8c0e-10e85587ed2d)
> - **세번째, 일정 구상이 끝났다면, 장소를 선택해서 나의 일정에 추가 및 제거하고 여행기간 동안의 여행 팁도 확인해보세요 !**
<br/>
 
## 4. 여행
![여행](https://github.com/hanyoko/THENADLEE/assets/119985173/cd99d45b-be40-4fd7-9380-6c21eb0d46ea)
> - **네번째, 완성된 일정을 일정 생성 버튼을 눌러 저장하고, 함께 힐링하는 시간을 가져봅니다.**
<br/>
 
---
<br/>
 
# 🔐 LOG IN
<br/>
 
## 로그인
![로그인](https://github.com/hanyoko/THENADLEE/assets/119985173/4c30c52b-b46b-4f27-8c51-d19c6da77dbb)
> - **The 나들이의 로그인 화면입니다.**
> - **가입 시 작성한 이메일이 아이디이며, 비밀번호는 영대소문자, 숫자 특수기호를 포함한 10~20자입니다.**
<br/>
 
## 회원가입
![회원가입](https://github.com/hanyoko/THENADLEE/assets/119985173/81c90cad-7010-4654-8fff-d8f6141bef87)

```js
[JoinPage.js]

const [formData,setFormData]=useState({
        m_name:"",
        m_pass:"",
        m_passch:"",
        m_nickname:"",
        m_email:"",
        m_phone:"",
        m_address1:"",
        m_address2:"",

    });

const check1=document.querySelector("#userAgeChecked");
const check2=document.querySelector("#userPolicyChecked");
const check3=document.querySelector("#userAgreementsChecked");

if(check1.checked&&check2.checked&&check3.checked==true)
```

> - **아이디가 없다면 회원가입을 통해 생성할 수 있습니다.**
>- **입력하는 개인정보 값을 `useState`에 담아 상태관리를 합니다.**
> - **개인정보를 작성한 후에 3가지의 동의 항목에 체크를 해야 회원가입이 가능합니다.**
<br/>
 
## 비밀번호 찾기
![비밀번호 찾기](https://github.com/hanyoko/THENADLEE/assets/119985173/c45490ed-99e0-4b9a-9138-156e3bf04e29)
> - **비밀번호를 잊었을 때 변경할 수 있도록 만들었습니다.**
<br/>
 
### 데이터베이스에 등록된 이메일 확인
![비밀번호 찾기 이메일 입력](https://github.com/hanyoko/THENADLEE/assets/119985173/1f95717d-1a34-49c6-a67f-dc69b3fb2ade)

```js
[FindPass.js]

...
    const onSubmit = (e) =>{
        e.preventDefault();
        axios.post(`${API_URL}/findPass`,findPassdata)
        .then(res=>{
            alert("이메일이 확인되었습니다.")
            setIdinfo(res.data)
            dispatch(setId(res.data))
        })
        .catch(e=>{console.log(e)})   
    }
...

```
> - **데이터베이스에 등록된 이메일이 확인된다면, 비밀번호 변경화면으로 넘어갑니다.**
<br/>
 
## 비밀번호 변경
![비밀번호 변경](https://github.com/hanyoko/THENADLEE/assets/119985173/4d5f25bd-0815-4332-a91d-3e5cbd2a942c)
> - **비밀번호 변경하기 버튼을 누르면, 비밀번호를 변경할 수 있는 칸이 생성됩니다.**
<br/>
 
### 비밀번호 변경
![비밀번호 변경 2](https://github.com/hanyoko/THENADLEE/assets/119985173/bdfdecd7-eaf4-45e8-8f83-2c15aa685309)
> - **새롭게 변경을 원하는 비밀번호를 조건에 맞게 설정합니다.**
<br/>
 
### 비밀번호 변경 10자 이상 아닐 때
![비밀번호 변경 10자 이상 아닐 때](https://github.com/hanyoko/THENADLEE/assets/119985173/990ad0d6-8ed6-402a-b544-2fe52dd2cc19)
> - **조건에 맞지 않은 비밀번호를 입력하면 변경이 되지 않습니다.**
<br/>
 
### 비밀번호 변경 일치하지 않을 때
![비밀번호 변경 일치하지 않을 때](https://github.com/hanyoko/THENADLEE/assets/119985173/f43ed233-a5fd-46cd-b25b-09e66b0b83a7)
> - **비밀번호가 일치하지 않으면 변경이 되지 않습니다.**
<br/>
 
### 비밀번호 변경 완료
![비밀번호 변경 완료](https://github.com/hanyoko/THENADLEE/assets/119985173/880faf9b-1e69-4a22-882f-28673f3e4519)

```js
[UpdatePass.js]

...
 const onSubmit = (e) => {
        //axios.put은 리소스 전체를 patch는 일부를 업데이트 할수있게 해준다.
        e.preventDefault();
        if(formData.m_pass==formData.m_passch){
            axios.patch(`${API_URL}/updatePass`,formData)
            .then(res=>{
                if(res.data){
                    alert('패스워드가 변경되었습니다.');
                    navigate('/login')
                }
            })
            .catch(e=>{
                console.log(e)
            })
        }else{
            console.log(formData.m_pass)
            console.log(formData.m_passch)
            alert('비밀번호가 일치하지 않습니다.')
        }
    }
...

```
> - **설정해둔 조건에 맞게 입력하면 "패스워드가 변경되었습니다." 라는 알림창과 함께 비밀번호 변경이 완료됩니다**
> - **변경된 비밀번호를 데이터베이스에 새롭게 저장해줍니다.**
<br/>
 
### 비밀번호 변경 후 로그인
![비밀번호 변경 후 로그인](https://github.com/hanyoko/THENADLEE/assets/119985173/b14db2e0-aeda-4f5e-a605-2d84b0054857)
> - **변경된 비밀번호로 로그인 해보았습니다.**
<br/>
 
## 로그인 상태
![로그인 상태](https://github.com/hanyoko/THENADLEE/assets/119985173/54ace903-12a2-4066-b62e-d6c91c0abf11)
```js
[Header.js]

...
function Header({moveto}){
    const isLogin=useSelector(state=>state.logincheck.isLogin);
    const username=getCookie("username");
    const dispatch =useDispatch();
    const logoutClick = () =>{
        removeCookie('username');
        removeCookie('useremail');
        dispatch(setLogout());
        alert("로그아웃 되었습니다.")
    }
    useEffect(()=>{
        if(username){
            dispatch(setLogin());
        }
    },[])
...

...
{ isLogin? <a href="#"onClick={logoutClick}><li>로그아웃</li></a>:<Link to="/login"><li>로그인</li></Link>}
...

```
> - **로그인 상태에서는 로그아웃으로 변경되어 있는 것을 확인할 수 있습니다.**
> - **로그인이 상태관리에 담겨있지 않을 때는 로그인 버튼으로 변경됩니다.**
<br/>
 
## 로그인 성공 console
![로그인 성공 console](https://github.com/hanyoko/THENADLEE/assets/119985173/ecc36096-4f5f-4ce3-824a-63d1bcaa915f)
> - **변경된 비밀번호의 console과 변경된 비밀번호로 로그인이 된 console 입니다.**
<br/>
 
