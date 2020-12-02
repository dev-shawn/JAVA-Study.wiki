## 구구단 만들기 예제


* Scanner 사용하여 값을 입력받는다.
* 변수와 print 를 통한 구구단 계산값을 출력한다.


```
import java.util.Scanner;

public class TimesTableApp {

	public static void main(String[] args) {
		
		System.out.println("구구단 중 출력할 단은? : ");
		Scanner scanner = new Scanner(System.in);
		int number = scanner.nextInt();
		
		System.out.println(number * 1);
		System.out.println(number * 2);
		System.out.println(number * 3);
		System.out.println(number * 4);
		System.out.println(number * 5);
		System.out.println(number * 6);
		System.out.println(number * 7);
		System.out.println(number * 8);
		System.out.println(number * 9);
	}
}
```