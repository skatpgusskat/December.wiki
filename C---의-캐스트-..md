캐스트
================   
Contents
--------------------

<a href='#개요'>1.</a> 개요<br/>

&nbsp;&nbsp;<a href='#암시'>1.1.</a> 암시적 캐스트<br/>

&nbsp;&nbsp;&nbsp;&nbsp;<a href='#문제'>1.1.1.</a> 문제가 발생하는 형변환<br/>

&nbsp;&nbsp;<a href='#명시'>1.2.</a> 명시적 캐스트<br/>

&nbsp;&nbsp;&nbsp;&nbsp;<a href='#static'>1.2.1.</a> static_cast<br/>
&nbsp;&nbsp;&nbsp;&nbsp;<a href='#dynamic'>1.2.2.</a> dynamic_cast<br/>
&nbsp;&nbsp;&nbsp;&nbsp;<a href='#const'>1.2.3.</a> const_cast<br/>
&nbsp;&nbsp;&nbsp;&nbsp;<a href='#reinterpret'>1.2.4.</a> reinterpret_cast<br/>
<br/><br/><br/><br/><br/><br/><br/><br/>

<a name='개요'>1.</a> 개요<br/><br/>
형변환(캐스트)은 아주 흔하게 발생한다.<br/><br/>
개발자가 직접 형변환하는 경우가 있는가 하면, 컴퓨터에 의해 개발자의 의도에 맞지 않게 형변환이 일어날 수 있다.<br/><br/>
그만큼 개발자는 형변환이 언제 일어나고, 어떤 문제가 발생하는지 알 필요가 있다.<br/><br/>

<a name='암시'>1.1.</a> 암시적 캐스트<br/><br/>
암묵적 캐스트의 예<br/>
int i = 65;<br/>
char c = i;<br/><br/>
특별한 캐스트 연산자를 사용하지 않고 형변환이 이루어지는 경우를 의미한다.<br/><br/>
암시적 캐스트는 컴파일 시점에서 무결성을 검사하며, 이 때 `허용`과 `컴파일러에 의한 값 변환`이라는 두가지 관점에서 이루어 진다. `허용`은 컴파일러가 오류를 발생시키지 않고 컴파일 한다는 뜻이며, 컴파일러가 기계어를 만들어내는 컴파일 시점에 `컴파일러에 의한 값 변환`이 발생한다.<br/><br/>
형변환 시 값이 변경되는 경우<br/>
- 실수 타입에서 정수 타입으로 형변환이 발생하는 경우, 실수의 소수점 이하 부분이 잘리게 된다. 반올림이 아님에 주의하자.
- 모든 타입에서 bool 타입으로 형변환할 떄, 모든 0이 아닌 수는 true 즉, 1로 바뀐다. 0은 그대로 0으로 남아 false의 의미를 갖는다.<br/><br/>

<a name='문제'>1.1.1.</a> 문제가 발생하는 형변환<br/><br/>
문제가 발생하는 정수 타입간의 형변환<br/>
int i = 131071;<br/>
unsigned short int i2us = i;<br/>
short i2s = i;<br/><br/>

문제가 발생하는 실수 타입간의 형변환<br/>
double d = 12345678901234.56789;<br/>
float d2f = d;<br/><br/>

문제가 발생하는 실수 타입에서 정수 타입으로 형변환<br/>
float f = 76543.21f;<br/>
short f2s = f;<br/>

문제가 발생하는 정수 타입에서 실수 타입으로 형변환<br/>
int big_i = 1234567890;<br/>
float i2f = big_i;<br/><br/>

문제가 발생하는 형변환의 공통적인 조건은 큰 타입에서 작은 타입으로 형변환이 일어난다는 것이다. 큰 타입의 변수에 담겨있던 값이 작은 타입의 변수에 담길 수 없을 만큼 크다면 물리적인 한계로 인해서 올바른 값을 담을 수 없게 된다. 이런 경우에는 값의 일부가 잘려나가거나 예상할 수 없는 이상한 값으로 변질되어 버린다.<br/><br/>
문제가 발생하는 경우와 형변환 시에 값이 변경되는 경우와 다른 점은 **결과를 예측할 수 있는지**의 차이다. 문제가 발생하는 경우는 결과를 예측할 수 없으므로 이런 실수를 하지 않도록 조심해야 한다.<br/><br/>

<a name='명시'>1.2.</a> 명시적 캐스트<br/><br/>
명시적 형변환의 예<br/>
int i = 65;<br/>
i = (char)i;<br/><br/>
명시적이라는 것은 눈에 보이는 방식으로 하는 것을 말한다. 명시적으로 형변환할 경우 굳이 다른 타입의 변수에 대입하지 않더라도 형변환이 일어나게 할 수 있다.<br/><br/>
명시적인 형변환을 할 때, 컴퓨터는 내부적으로 임시 변수를 만든다. 예를 들면 (char)i 라고 적는다면, 내부적으로 char 타입의 변수가 하나 만들어진다. 그리고는 i의 값이 이 변수에 대입되면서 형변환을 발생한다.<br/><br/>
형변환을 사용하여 값을 변경하는 경우, 명시적인 형변환을 사용해서 그 의도를 명확히 할 수 있다. 이렇게 할 경우 컴퓨터가 해당 형변환에 대해 경고 메시지를 발생하지 않고, 그 코드를 보게 될 동료에게까지 의도를 알릴 수 있다.<br/><br/>

<a name='static'>1.2.1.</a> static_cast<br/><br/>
static_cast 용례<br/>
Ship* pShip = static_cast<Ship*>( pAircraft );<br/><br/>
static_cast 사용 조건<br/>
- 실수형과 정수형, 정수형과 열거형 등. 기본 데이터 타입간의 변환에 사용 가능 .<br/>
- 상속관계의 클래스 계층 변환에 사용 가능 .<br/>
- 런타임 타입 검사를 하지 않는다.<br/>
- 다중 상속에서 기본 클래스 간의 타입 변환이 불가능 .<br/>
- 서로 다른 타입의 포인터 간의 타입 변환은 불가능하지만 ,<br/>
- void 포인터를 다른 타입의 포인터로 변환하는 것은 가능 .<br/><br/>
void 포인터를 사용한 포인터 변환 예<br/>
void* pVoid = &IntValue;<br/>
char* pChar = static_cast<char*>( pVoid );<br/><br/>

상속관계의 클래스 계층간의 변환 시 자식 클래스 객체에 부모 클래스 객체를 대입할 경우 문제를 일으킬 가능성이 있다.<br/>
dynamic_cast 를 사용하여 이를 방지할 수 있다.<br/><br/>

<a name='dynamic'>1.2.2.</a> dynamic_cast<br/><br/>
dynamic_cast용례<br/>
Ship* pShip = dynamic_cast<Ship*>( pAircraft );<br/><br/>
dynamic_cast사용 조건<br/>
- '포인터나 참조자의 타입'을 부모 클래스에서 자식 클래스로 다운 캐스트할 때 사용할 수 있다.<br/>
- 다중 상속에서 부모 클래스간의 안전한 타입 캐스팅에서 사용할 수 있다.<br/>
- 상속 관계 안에서만 사용할 수 있다.<br/>
- 하나 이상의 가상 함수가 있는 경우에만 사용할 수 있다.<br/>
- 컴파일러의 RTTI 설정이 켜져 있어야 한다.( 즉, 다형성을 사용할 때만 쓸 수 있다. )<br/><br/>
dynamic_cast는 다음과 같은 형변환에서 발생하는 문제를 잡아낼 수 있다.<br/>
Aircraft pAir = static_cast<Aircraft*>( pShip );<br/>
이 형변환은 Aircraft 클래스에 있고 Ship 클래스에 없는 정의로 인해, 혹은 순수가상함수에 의해 런타임 에러를 일으킬 수 있다.<br/>
하지만 dynamic_cast 는 이를 방지하기 위해, 객체를 조사하고, 문제를 일으킬 가능성이 있다면 객체를 리턴하지 않는다.
대신 포인터였다면 NULL 값을, 참조자라면 bad_cast 예외를 던진다.<br/><br/>
결론적으로 dynamic_cast는 다형성을 포함한 상속관계에서 형변환을 할 때 발생할 수 있는 문제를 방지하기 위해 사용한다고 볼 수 있다.<br/>
이 객체를 조사하는 과정에 의해 static_cast가 dynamic_cast에 비해 두배 이상 빠르다.<br/><br/>

<a name='const'>1.2.3.</a> const_cast<br/><br/>
const_cast용례<br/>
const int* pConstInt = new int(10);<br/>
int* pInt = const_cast(pConstInt);<br/>
*pInt = 200;<br/>
이 경우 pConstInt 의 상수성이 제거되면서 pInt 로 포인터가 복사된다. pInt 에는 상수성이 없으므로 포인터의 대상값을 아무런 문제없이 변경할 수 있다.<br/><br/>
const CSample* pSample = new CSample;<br/>
CSample* pSample1 = const_cast<CSample*>( pSample ); <br/>
pSample1->m = 10;<br/>
위의 코드에서 처럼 상수 목적으로 생성된 CSample 객체가 필요에 의해 변수 목적(pSample1->m = 10)으로 사용되는 경우 이것을 일단 변수 객체 포인터로 변환해야 한다.<br/><br/>
주의사항<br/>
const int ConstInt = 10;<br/>
int* pInt = const_cast<int*>( &ConstInt );<br/>
*pInt = 200;<br/>
이 경우 문제를 일으킬 가능성이 있다. 상수 객체의 상수성을 제거해서 상수성이 없는 값을 복사하여 사용하는 것은 가능하지만, 캐스팅된 상수 객체 자체의 내용을 바꿀수는 없다.<br/><br/>

<a name='reinterpret'>1.2.4.</a> reinterpret_cast<br/><br/>
사용 조건<br/>
- 전혀 관계없는 클래스 간의 변환이 가능하다.<br/>
- 상속관계가 없는 클래스 간의 변환도 가능하다.<br/>
- 상수성 제거는 불가능하다.<br/><br/>
제약조건이 거의 없지만, 캐스팅 결과가 컴파일러에 따라 다를 수 있다. 게다가 잘못된 주소값을 입력해도 컴파일 에러를 일으키지 않는 경우가 많기 때문에, 런타임에 문제가 발생하는 경우가 많다.<br/>
사용하지 않기를 권장한다.<br/><br/>

출처<br/>
http://prostars.tistory.com/53
<br/>
http://javawoo.tistory.com/40