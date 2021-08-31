# 한 페이지 내에서 동일한 state의 반복된 전파를 막는 법
​
- 이번 프로젝트 회원가입 페이지의 state가 `회원가입 전체 페이지 -> 현재 보여주는 페이지 -> 해당 기능을 수행하는 컴포넌트` 단계로 반복 전파되는 구조를 띠고 있었습니다.
​
- 위와 같은 구조는 state의 현재 값을 특정할 수 없고 코드가 늘어진다는 오류가 있습니다. 회원가입 페이지를 벗어나면 사용하지 않는 state이기 때문에 Redux에서 관리하기에도 애매한 부분이 있었습니다.
​
---
​
## Context API를 사용하자
​
- createContext로 state를 회원가입 전역에서 사용할 수 있도록 만들고, 필요한 페이지에서 useContext hook으로 값을 가져오는 방식을 사용했습니다.
​
```typescript
import React from 'react';
// api
import apis from 'src/shared/api';
// redux
import { useDispatch } from 'react-redux';
import { activeAlert } from 'src/redux/modules/AlertModule/alert';
// image upload
import uploadProfileImage from 'src/util/imageUpload';
// type
import { userInfo } from '../SignUpWrapper';
​
export const signUpStatus = React.createContext(null);
​
const createMemorizeState = (state: string | number, setState) => {
  return React.useMemo(
    () => ({
      state,
      setState,
    }),
    [state]
  );
};
​
const useProvideSignUp = () => {
  const dispatch = useDispatch();
​
  const [page, setPage] = React.useState<number>(1);
​
  const [region, setRegion] = React.useState<string>('서울');
  const [city, setCity] = React.useState<string>('');
  const [gender, setGender] = React.useState<number>(null);
  const [age, setAge] = React.useState<string>('');
  const [profile, setProfile] = React.useState<string>(null);
​
  const pageState = {
    page,
    setPage,
  };
  const regionState = createMemorizeState(region, setRegion);
  const cityState = createMemorizeState(city, setCity);
  const genderState = createMemorizeState(gender, setGender);
  const ageState = createMemorizeState(age, setAge);
  const profileState = createMemorizeState(profile, setProfile);
​
  const SignUp = (userInfo: userInfo) => {
    if (!profile) {
      dispatch(
        activeAlert({
          status: true,
          errorMsg: '프로필 이미지를 등록해주세요.',
        })
      );
​
      return;
    }
​
    uploadProfileImage(profile).then((res) => {
      const profileImg = res;
​
      apis
        .SignUp({
          ...userInfo,
          profileImg,
          region,
          city,
          gender,
          age: parseInt(age, 10),
        })
        .then(() => setPage((page: number) => page + 1))
        .catch(() =>
          dispatch(
            activeAlert({
              status: true,
              errorMsg: '회원가입에 실패 하였습니다.\n나중에 다시 시도해주세요',
            })
          )
        );
    });
  };
​
  return {
    pageState,
    regionState,
    cityState,
    genderState,
    ageState,
    profileState,
    SignUp,
  };
};
​
const SignUpContext = ({ children }) => {
  const signUp = useProvideSignUp();
​
  return <signUpStatus.Provider value={signUp}>{children}</signUpStatus.Provider>;
};
​
export default SignUpContext;
```
​
---
​
### 적용 이전 코드
​
```javascript
<Formik
  initialValues={{
    pNum: '',
    userId: '',
    password: '',
    nickname: '',
  }}
  validationSchema={yup.object({
    pNum: yup
      .string()
      .matches(phoneRegExp.hyphen, '-을 제외한 숫자만 입력해 주세요')
      .matches(phoneRegExp.number, '숫자만 입력해 주세요')
      .matches(phoneRegExp.phoneNumber, '전화번호 형식이 아닙니다.'),
    userId: yup
      .string()
      .matches(idRegExp, '아이디는 영문자로 시작해야 하며 영문자 또는 숫자만 사용 가능합니다')
      .min(6, '아이디를 6~14자로 입력해 주세요')
      .max(14, '아이디를 6~14자로 입력해 주세요'),
    password: yup
      .string()
      .matches(pwdRegExp, '비밀번호는 숫자, 영문자, 특수문자(!@#$%^&*()?_~)만 사용할 수 있습니다')
      .min(8, '비밀번호를 8자 이상 입력해 주세요'),
    nickname: yup
      .string()
      .min(1, '닉네임을 입력해주세요')
      .max(16, '닉네임은 16자까지 입력할 수 있습니다'),
  })}
  onSubmit={(values, { setSubmitting }) => {
    signUp(values);
    setSubmitting(false);
  }}
>
  {(formik) => (
    <form onSubmit={formik.handleSubmit}>
      {page === 1 ? (
        <PhoneAuth
          pNum={formik.values.pNum}
          setPnum={formik.handleChange('pNum')}
          setPage={setPage}
          errorMsg={formik.errors.pNum}
        />
      ) : null}
​
      {page === 2 ? (
        <EnterIdPwd
          userId={formik.values.userId}
          setUserId={formik.handleChange('userId')}
          password={formik.values.password}
          setPassword={formik.handleChange('password')}
          pwdCheck={pwdCheck}
          setPwdCheck={setPwdCheck}
          setPage={setPage}
          idErrorMsg={formik.errors.userId}
          pwdErrorMsg={formik.errors.password}
        />
      ) : null}
​
      {page === 3 ? (
        <FillOutProfile
          nickname={formik.values.nickname}
          setNickname={formik.handleChange('nickname')}
          age={age}
          setAge={setAge}
          setGender={setGender}
          setRegion={setRegion}
          setCity={setCity}
          setProfile={setProfile}
          nickErrorMsg={formik.errors.nickname}
        />
      ) : null}
    </form>
  )}
</Formik>
```
​
- 하나의 페이지에 너무 많은 props가 전달되고 있는 것을 확인할 수 있습니다.
​
---
​
### 적용 이후 코드
​
```typescript
<Formik
  initialValues={{
    pNum: '',
    userId: '',
    password: '',
    nickname: '',
  }}
  validationSchema={yup.object({
    pNum: yup
      .string()
      .matches(phoneRegExp.hyphen, '-을 제외한 숫자만 입력해 주세요')
      .matches(phoneRegExp.number, '숫자만 입력해 주세요')
      .matches(phoneRegExp.phoneNumber, '전화번호 형식이 아닙니다.'),
    userId: yup
      .string()
      .matches(idRegExp, '아이디는 영문자로 시작해야 하며 영문자 또는 숫자만 사용 가능합니다')
      .min(6, '아이디를 6~14자로 입력해 주세요')
      .max(14, '아이디를 6~14자로 입력해 주세요'),
    password: yup
      .string()
      .matches(pwdRegExp, '비밀번호는 숫자, 영문자, 특수문자(!@#$%^&*()?_~)만 사용할 수 있습니다')
      .min(8, '비밀번호를 8자 이상 입력해 주세요'),
    nickname: yup
      .string()
      .min(1, '닉네임을 입력해주세요')
      .max(16, '닉네임은 16자까지 입력할 수 있습니다'),
  })}
  onSubmit={(values: userInfo, { setSubmitting }) => {
    SignUp(values);
    setSubmitting(false);
  }}
>
  {(formik) => (
    <form onSubmit={formik.handleSubmit}>
      <PhoneValidationCheck formik={formik} />
      <EnterIdPwd formik={formik} />
      <FillOutProfile formik={formik} />
    </form>
  )}
</Formik>
```
​
- 한 페이지에 props로 전달하는 값이 확연히 줄어든 모습을 확인할 수 있습니다.
​
- state 전파 억제 이외의 장점으로는 이전에 Redux에서 상태를 관리할 때는 페이지가 willUnmount 될 때마다 state를 초기화하는 action을 dispatch 시켜야 했지만 위 방법은 회원가입 페이지를 벗어나면 모든 state 값이 초기화되기 때문에 따로 초기화 시키는 코드를 작성하지 않아도 된다는 편리함이 있습니다.