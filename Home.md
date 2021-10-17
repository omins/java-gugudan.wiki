## 안녕하세요! Omin의 '자바를 활용한 구구단 프로그램' 위키입니다.

본 프로그램은 '자바지기' 박재성님이 인프런을 통해 개설하여주신,
'만들어 가면서 배우는 JAVA 플레이그라운드' 강의를 학습하는 과정에서 작성한 구구단 프로그램입니다. 



## 프로그램 소개
프로그램은 'src' 폴더에서 확인하실 수 있듯이, 'GugudanPractice', 'GugudanPracticeHard', 그리고 'Gugudan'으로 구성되어 있습니다.

###Gugudan
Gugudan은 GugudanPractice와 GugudanPracticeHard에서 반복적으로 사용되는 연산 작업과 출력 작업의 메소드를 포함한 클래스입니다. 
calculate 메소드는 구구단 프로그램에서의 '단'을 뜻하는 int형 변수 times와, '곱하는 수'의 범위를 뜻하는 int형 변수 number를 인자로 받습니다.
해당 메소드의 반복문에서는, result 배열을 선언하여, number의 값 만큼 그 길이를 할당한 후, times * number를 result[i]로 초기화하고, 이를 number만큼 반복합니다.
(구구단이면 9 번, 오오단이면 5번, 팔칠단이면 7번 반복하게 되는 것이죠.)

다음으로 print 메소드는, int형 배열 result를 인자로 받고, 반복문을 통해 calculate에서 연산하여 초기화 한 result의 i 번째 값을 result의 길이만큼 출력하는 메소드 입니다.

calculate와 print 메소드를 사전에 정의함으로써, GugudanPractice와 GugudanPracticeHard에서는 구구단에서의 단 수와, 그 단에서 곱하는 범위를 인자로 전달함으로써 손쉽게 프로그래밍 할 수 있었습니다. 



###GugudanPractice
GugudanPractice는 사용자의 int형 입력 값을 활용하여, n*n 단을 구현하는 프로그램입니다.
사용자가 '5'를 입력하면 오오단, '9'를 입력하면 구구단이 출력되는 기본적인 구구단 프로그램입니다.

###GugudanPracticeHard
GugudanPracticeHard 는 위 과정에서 심화하여,

사용자의 입력 값("8,7", "5,9")를 쉼표를 포함한 문자열로 입력 받고, 이를 'inputValue.split'을 활용하여 분리합니다.

이어서 문자열 형태의 두 수를 정수로 변환하기 위해 int first와 second 변수 선언 후 각각 Integer.parseInt(splitedValue[i])로 초기화 합니다.

마지막으로, 사전에 정의한 메소드 Gugudan.calculate과 Gugudan.print를 통하여 연산 및 출력합니다.



## 강의를 수강하며
다행히도, 학교 강의 및 '모두를 위한 컴퓨터 과학(CS50)'을 통해 C언어 문법에 아주 조금은 익숙해지고 있는 저에게 본 강좌에서 배우는 기본적인 Java 문법이 생소하진 않았습니다만, 
Java 코드를 작성하는 방법 뿐만 아니라, 프로그래밍을 학습하는 방법과 자세를 배울 수 있다는 점이 다른 강좌와의 큰 차이점이라고 생각하고, 프로그래밍에 입문한 사람에게는 좋은 기반을 다질 수 있는 강의라고 생각합니다. 


