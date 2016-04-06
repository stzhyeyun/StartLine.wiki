# StartLine
> 과제 저장소.

### / Task 1 ActionScript
> 필수 과제 "Matching System"을 ActionScript로 포팅.

### / Task 2 Starling
> Starling 엔진을 사용, 마우스 액션에 따라 윈도우를 출력하는 GUI 만들기.

### / Reference
> 참고 파일.

```ActionScript
package
{
	import flash.display.Sprite;
	
	import starling.core.Starling;
	
	[SWF(width="1280", height="720", frameRate="60", backgroundColor="#000000")]
	
	public class GUI extends Sprite
	{
		private var _main:Starling;
		
		public function GUI()
		{
			// 스탈링 생성 및 시작
			_main = new Starling(Main, stage);
			_main.start();
		}
	}
}
```

---
냥냐냥냐
냥냐냥냐
냥냐냥냐
냥냐냥냐
냥냐냥냐
냥냐냥냐