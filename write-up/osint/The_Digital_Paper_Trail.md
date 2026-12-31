- solved by @YeonHo0718

전체 플래그는 의도적으로 네 개의 조각으로 나뉘어 있습니다. 각 조각은 서로 다른 증거에서 얻을 수 있습니다.

하단의 과정을 거쳐 플래그를 획득하였습니다. 

```text
계정 신청서 (Account Request Form)
        ↓
    D4rkBunny
        ↓
    Instagram
        ↓
  Instagram 게시물
        ↓
  Instagram 스토리
        ↓
   X / Twitter
        ↓
  인코딩된 메시지
        ↓
    최종 플래그
```

---

**Account Request Form**

첫 번째 증거는 계정 신청서(Account Request Form)입니다.

![계정 신청서](../../images/01-account-request-form.jpg)

신청서의 개인정보는 대부분 흐리게 처리되어 있어 유용한 정보를 바로 추출하기 어렵습니다.

하지만 두 개의 항목이 눈에 띕니다.

사용자명(Username) 항목에는 다음 값이 있습니다.

```text
wew000ow
```

더 중요한 것은 신청서 하단에 손글씨로 적힌 담당자 이름(Staff Name)입니다.

```text
d.4rkbunny
```

이것이 첫 번째 주요 OSINT 피벗(다음 조사로 이어지는 단서)입니다.

흐리게 처리된 항목을 모두 복원하려 하기보다는 다음의 고유 식별자에 집중해야 합니다.

```text
d.4rkbunny
```

이 사용자명의 변형을 여러 소셜 플랫폼에서 검색하면 다음 신원에 도달합니다.

```text
D4rkBunny
```

이렇게 첫 번째 플래그 조각을 얻습니다.

```text
d.4rkbunny
```

현재까지의 플래그:

```text
Thryve{d.4rkbunny_??????_????????????_??????????????}
```

---

식별자 D4rkBunny는 이후 OSINT 조사의 주요 피벗으로 사용할 수 있습니다.

해당 Instagram 계정에는 추가 단서가 있습니다.

여기서 중요한 점은 Instagram 계정을 최종 목적지로 여겨서는 안 된다는 것입니다.

이 챌린지는 디지털 흔적이라는 개념을 중심으로 만들어졌으므로, 발견한 모든 신원에 대해 추가 정보가 있는지 확인해야 합니다.

---

**Instagram 게시물 조사하기**

![Instagram 게시물: 손글씨가 적힌 노트가 놓인 커피 테이블](../../images/02-instagram-post.jpg)

Instagram 게시물 중 하나에 노트가 놓인 커피 테이블이 나옵니다.

노트에는 다음과 같은 손글씨 글이 적혀 있습니다.

> the light felt different today.  
> i walked slower than usual.  
> small details stay with you longer than you think.  
> the street turned just before the corner.  
> an old sign,  
> a faded blue door,  
> and a smell of coffee.  
> some things never change.  
> people do.

번역:

> 오늘은 빛이 다르게 느껴졌다.  
> 나는 평소보다 천천히 걸었다.  
> 사소한 것들은 생각보다 오래 마음에 남는다.  
> 길은 모퉁이 바로 앞에서 꺾였다.  
> 낡은 간판,  
> 빛바랜 파란 문,  
> 그리고 커피 향기.  
> 어떤 것들은 결코 변하지 않는다.  
> 사람은 변한다.

페이지 맨 아래에는 별도의 한 줄이 있습니다.

```text
folded. twice
```

이 줄은 의도적으로 나머지 글과 다르게 쓰였습니다.

다음 문구는

```text
folded. twice
```

평범한 일기 내용이 아니라 단서 역할을 합니다.

이 표현("두 번 접힌")은 무언가를 재배열하거나, 접거나, 겉으로 드러난 것 이상으로 해석해야 함을 암시합니다.

이 챌린지에서 복원해야 할 중요한 값은 다음과 같습니다.

```text
folded_twice
```

이것이 플래그의 세 번째 조각이 됩니다.

현재 진행 상황:

```text
Thryve{d.4rkbunny_??????_folded_twice_??????????????}
```

---

**Instagram 스토리 조사하기**

다음 중요한 단서는 Instagram 스토리에 있습니다.

스토리에는 다음 내용이 담긴 터미널 형태의 화면이 표시됩니다.

![Instagram 스토리: 플래그 일부가 보이는 터미널 형태의 화면](../../images/03-instagram-story.jpg)

```text
/root/D4rkBunny/secret.txt

[*] Access granted.
user: D4rkBunny
clearance: admin

retrieving data...
100%

you found what you were looking for?

Thryve{██████_051NT!_██████}
```

이 터미널은 앞서 발견한 신원을 확인해 줍니다.

```text
D4rkBunny
```

또한 플래그의 일부를 보여 줍니다.

눈에 보이는 부분은 다음과 같습니다.

```text
051NT!
```

이것이 두 번째 플래그 조각입니다.

따라서 현재 플래그는 다음과 같습니다.

```text
Thryve{d.4rkbunny_051NT!_folded_twice_??????????????}
```

하지만 플래그는 아직 완성되지 않았습니다.

스토리에는 다음 메시지("계속 찾아봐")도 있습니다.

```text
keep looking
- D4rkBunny
```

이는 조사를 계속해야 한다는 중요한 신호입니다.

---

**X계정 조사하기**

이 시점에서 다음 신원을 확인했습니다.

![인코딩된 문자열이 포함된 d.4rkbunny의 X / Twitter 게시물](../../images/04-x-post.png)

```text
D4rkBunny
```

올바른 OSINT 접근법은 다른 플랫폼에서도 같은 신원을 검색하는 것입니다.

D4rkBunny를 검색하면 X/Twitter 계정을 찾을 수 있습니다.

해당 Twitter 게시물에는 다음 글이 있습니다.

> Truth rarely hides in darkness.  
> It hides in plain sight.  
> We search for answers

번역:

> 진실은 좀처럼 어둠 속에 숨지 않는다.  
> 진실은 훤히 보이는 곳에 숨어 있다.  
> 우리는 답을 찾는다

이 메시지 바로 뒤에는 인코딩된 것으로 보이는 긴 값이 이어집니다.

```text
3gH2XyCOoAtSdw2fUpmEuQ==.U8+BlMqBJWt0FebC.MefQLtZxyrgkFFYw2J6CtFWyk5O5kKyk9hThd9A7mhdrGMRgwbNOJkfk5j2nbAWdFUbVkIh9QRq4/7EXkQmYrR1GcACKwWhZR7RHCoBQxbgl6t2J3XAehLVPJjQg/d253kAwTHd89BJuSVlOe7iGyn1RjdA=
```

난독화된 문자열을 확인할 수 있습니다. 

---

**인코딩 식별하기**

가장 먼저 주목할 것은 문자 집합입니다.

이 문자열에는 다음이 포함되어 있습니다.

- 대문자
- 소문자
- 숫자
- `+`
- `/`
- `=`

이는 표준 Base64 데이터의 특징입니다.

`=` 문자는 Base64 패딩으로도 흔히 사용됩니다. RFC 4648은 표준 Base64 문자 집합과 패딩 방식을 정의합니다.

하지만 중요한 세부 사항이 하나 있습니다.

이 값은 점을 기준으로 세 부분으로 나뉘어 있습니다.

```text
PART1.PART2.PART3
```

따라서 전체 값을 하나의 연속된 문자열로 Base64 디코더에 그대로 붙여 넣어서는 안 됩니다.

대신 세 구성 요소를 각각 따로 다루어야 합니다.

---

**Twitter 페이로드 디코딩하기**

값을 나누면 다음과 같습니다.

```text
3gH2XyCOoAtSdw2fUpmEuQ==
```

```text
U8+BlMqBJWt0FebC
```

```text
MefQLtZxyrgkFFYw2J6CtFWyk5O5kKyk9hThd9A7mhdrGMRgwbNOJkfk5j2nbAWdFUbVkIh9QRq4/7EXkQmYrR1GcACKwWhZR7RHCoBQxbgl6t2J3XAehLVPJjQg/d253kAwTHd89BJuSVlOe7iGyn1RjdA=
```

각 구성 요소는 Base64와 호환되는 문자를 사용합니다.

여기서 얻을 수 있는 중요한 OSINT 교훈은 인코딩을 식별하는 것이 시작에 불과하다는 점입니다. 인코딩된 데이터는 플래그 자체가 아니라 조사의 추가 단계로 사용되고 있습니다.

복호화 키는 제작자의 Discord 계정에서 "Note" 부분 또는 자기소개(bio)에서 찾을 수 있습니다.

![노트와 자기소개에 "dark_archive"가 적힌 D4rkBunny의 Discord 프로필](../../images/05-discord-profile.jpg)

의도된 디코딩/복호화 과정을 따르면 마지막으로 남은 조각이 드러납니다.

```text
574R_1N_7H3_5K
```

이것이 네 번째이자 마지막 플래그 조각입니다.

---

**플래그 재구성하기**

이제 네 조각을 모두 모았습니다.

조각 1 — 계정 신청서

```text
d.4rkbunny
```

조각 2 — Instagram 스토리

```text
051NT!
```

조각 3 — Instagram 게시물

```text
folded_twice
```

조각 4 — X/Twitter

```text
574R_1N_7H3_5K
```

의도된 순서대로 조각을 합치면 다음과 같습니다.

```text
Thryve{d.4rkbunny_051NT!_folded_twice_574R_1N_7H3_5K}
```

---

### 최종 플래그

```text
Thryve{d.4rkbunny_051NT!_folded_twice_574R_1N_7H3_5K}
```

---

