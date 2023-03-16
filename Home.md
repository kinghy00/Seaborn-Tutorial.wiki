## **Properties of Mark objects**

### **Coordinate properties**

**x, y, xmin, xmax, ymin, ymax**

- 좌표의 속성은 플롯에서 마크가 그려지는 위치를 결정한다.
- 일반적으로 x좌표는 가로축, y좌표는 세로축이다.
- 일부 마크는 하나 또는 두 변수에 대해 스팬(예: 최소, 최대) 매개변수화를 허용한다.
- 다른 마크는 x와 y를 허용하지만 기준선 매개 변수를 사용하여 스팬을 표시할 수도 있다.
- 레이어의 `orient`(방향) 매개변수에 따라 작동 방식이 결정된다.
- 변수에 숫자 데이터가 포함되지 않은 경우 배율은 데이터를 화면에 그릴 수 있도록 변환한다.
- 예를 들어, **`Nominal`** scale은 각 고유 범주에 정수 인덱스를 할당하고 **`Temporal`(**시간) scale는 날짜를 시간으로 나타낸다:

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/31e99c15-4111-4d45-adc4-1070f89bec7a/Untitled.png)

## **Color properties**

### **color, fillcolor, edgecolor**

- 모든 mark 들은 색이 주어진다. 그리고, 많은 mark 들은 테두리와 색을 구분할 수 있다.
- 그냥 단순히 color 값을 설정하면, 두가지 모두를 설정할 수 있는데 , 더 구체적으로 속성을 설정하면 더 다양하게 컬러를 구현할 수 있다.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6f553e05-b43d-417c-a260-79cea70ff567/Untitled.png)

- color 속성이 매핑된 경우, 기본 팔레트는 스케일의 타입에 따라 달라진다.
- Nominal 척도(scale)는 불규칙한 색상을 사용하는 반면 연속(시간) 척도(scale)은 하나의 색상이 그라데이션을 사용한다.
- (참고) 기본 연속 scale은 식별성을 개선하기 위해 향후 업데이트에서 변경될 수 있다.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e4c729d1-5552-4b0d-a1ca-58913ca3ab08/Untitled.png)

- 색상 scale은 'viridis', 'rocket' 또는 'deep'과 같이 팔레트 이름으로 매개변수화되어있다.
- 일부 색상표 이름에는 단순 그라디언트(예: 'dark:blue') 또는 cubehelix(그라데이션 색상) 시스템(예: 'ch:start=.2,rot=-.4`) 등의 매개변수가 포함될 수 있다.
- [[color palette tutorial](https://seaborn.pydata.org/tutorial/color_palettes.html)](https://seaborn.pydata.org/tutorial/color_palettes.html) 에서 더 자세한 색깔들을 볼 수 있다.

- 연속적인 scale은 색상을 튜플로 매개변수화 할 수도 있다.
- Nominal scale 일 때에는 개별 색상 값으로 지정하거나 데이터 값을 색상에 직접 매핑하는 딕셔너리로 만들 수 있다.
- 개별 색상은 다양한 형식으로 지정할 수 있다.
    
    like this! 
    These include indexed references to the current color cycle (`'C0'`), single-letter shorthands (`'b'`), grayscale values (`'.4'`), RGB hex codes (`'#4c72b0'`), X11 color names (`'seagreen'`), and XKCD color survey names (`'purpleish'`):
    

### **alpha, fillalpha, edgealpha**

- `alpha` 속성은 마크의 불투명도를 결정한다. `alpha` 를 낮추면 오버플로팅을 할 때 밀도를 표현하는 데 도움이 될 수 있다:
- `alpha` 속성을 매핑하면 마크가 겹치지 않는 경우에도 중요도를 전달하고 `color`scale과 결합하여 두 변수를 나타낼 수 있으므로 유용하다.
- 또한 `alpha`가 낮은 색상은 채도가 낮게 표시되므로 막대와 같이 채워진 큰 마크의 모양을 개선할 수 있다.
- `color` 와 마찬가지로 일부 마크는 추가 제어를 위해 별도의 `edgealpha` 및 `fillalpha` 속성을 정의한다.