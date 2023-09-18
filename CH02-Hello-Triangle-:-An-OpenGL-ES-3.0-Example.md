# CH 02. Hello Triangle : An OpenGL ES 3.0 Example

Created: 2023년 7월 27일 오전 10:55

OpenGL ES 3.0의 기본 개념을 소개하기 위해 간단한 예제부터 시작하겠습니다. 이 장에서는 하나의 삼각형을 그리는 OpenGL ES 3.0 프로그램을 작성하는 데 필요한 사항을 보여줍니다. 우리가 작성할 프로그램은
지오메트리를 그리는 OpenGL ES 3.0 애플리케이션의 가장 기본적인 예제입니다. 이 장에서는 다음과 같은 개념을 다룹니다:

- EGL로 온스크린 렌더링 표면 만들기
- 버텍스 및 프래그먼트 셰이더 로드하기
- 프로그램 오브젝트 생성, 버텍스 및 프래그먼트 셰이더 연결, 그리고
  프로그램 개체 연결하기
- 뷰포트 설정하기
- 컬러 버퍼 지우기
- 간단한 프리미티브 렌더링하기
- 컬러 버퍼의 내용을 EGL 창에 표시하기
  표면 OpenGL ES 3.0으로 삼각형을 그리기 시작하려면 상당한 수의 단계가 필요합니다. 이 장에서는 이러한 각 단계의 기본 사항을 살펴봅니다. 이 책의 뒷부분에서는 이러한 각 단계에 대한 세부 사항을 작성하고 API를 추가로 문서화합니다. 여기서는 첫 번째 간단한 예제를 통해 OpenGL ES 3.0으로 애플리케이션을 만드는 데 필요한 사항을 파악할 수 있도록 하는 것이 목적입니다.

## Code Framework

이 책에서는 OpenGL ES 3.0 프로그램 작성에 유용한 함수의 프레임워크를 구성하는 유틸리티 함수 라이브러리를 구축합니다. 이 책의 예제 프로그램을 개발하면서 다음과 같은 몇 가지 목표를 세웠습니다.
코드 프레임워크:

1. 간단하고, 작고, 이해하기 쉬워야 합니다. 우리는 다음과 같이 하고 싶었습니다.
   우리가 개발한 거대한 코드 프레임워크보다는
   관련 코드 프레임워크에 집중하고 싶었습니다. 그래서 우리는
   프레임워크에 초점을 맞추고 예제 프로그램을
   쉽게 읽고 이해할 수 있도록 노력했습니다. 프레임워크의 목표는 다음과 같습니다.
   각 예제에서 중요한 OpenGL ES 3.0 API의
   개념에 집중할 수 있도록 하는 것입니다.
2. 이식성이 있어야 합니다. 가능한 한 OpenGL ES 3.0이 있는 모든 플랫폼에서 샘플 코드를 사용할 수 있기를 원했습니다.
   이 책의 예제를 살펴보면서 우리가 사용하는 새로운 코드 프레임워크 함수를 공식적으로 소개할 것입니다. 또한 부록 C에서 코드 프레임워크에 대한 전체 문서를 찾을 수 있습니다. 예제 코드에서 이름이 es로 시작하는 함수(예: `esCreateWindow()`)는 이 책에서 샘플 프로그램을 위해 작성한 코드 프레임워크의 일부입니다.

## Where to Download the Examples

책 웹사이트에서 예제를 다운로드할 수 있는 링크를 찾을 수 있습니다.
[opengles-book.com](http://opengles-book.com/). 이 글을 쓰는 현재, 소스 코드는 Windows, Linux, Android 4.3+ NDK, Android 4.3+ SDK(Java) 및 iOS7에서 사용할 수 있습니다. Windows의 경우 이 코드는 Qualcomm OpenGL ES 3.0 에뮬레이터, ARM OpenGL ES 3.0 에뮬레이터 및 PowerVR OpenGL ES 3.0 에뮬레이터와 호환됩니다.
Linux에서 현재 사용 가능한 에뮬레이터는 Qualcomm OpenGL ES 3.0 에뮬레이터 및 PowerVR OpenGL ES 3.0 에뮬레이터입니다. 코드는 여기에 언급된 것 외에도 모든 Windows 또는 Linux 기반 OpenGL ES 3.0 구현과 호환되어야 합니다. 개발 툴의 선택은 개발 도구의 선택은 독자의 몫입니다. 저희는 Windows와 Linux에서 크로스 플랫폼 빌드 생성 도구인 cmake를 사용했습니다.
Microsoft Visual Studio, Eclipse, Code::Blocks,
및 Xcode를 사용할 수 있습니다.

## Hello Triangle Example

Hello Triangle 예제 프로그램의 전체 소스 코드를 살펴봅시다. 예제 2-1에 나와 있습니다. 고정 함수 데스크톱 OpenGL에 익숙한 독자들은 고정 함수 데스크톱 OpenGL에 익숙한 독자들은 아마도 이것이 단순한 삼각형을 그리기 위해 많은 코드라고 생각할 것입니다. 데스크톱 OpenGL에 익숙하지 않은 데스크톱 OpenGL에 익숙하지 않은 분들도 아마 이 코드가 삼각형을 그리는 데만 많은 코드라고 생각하실 겁니다! OpenGL ES 3.0은 완전한 셰이더 기반이므로, 셰이더 없이는 적절한 셰이더를 로드하고 바인딩하지 않으면 어떤 지오메트리도 로드하고 바인딩하지 않으면 어떤 지오메트리도 그릴 수 없습니다. 즉, 렌더링에 더 많은 설정 코드가 필요하다는 뜻입니다. 렌더링하는 데 더 많은 설정 코드가 필요합니다.

## Using the OpenGL ES 3.0 Framework

프레임워크를 사용하는 각 애플리케이션은 `esMain`이라는 메인 진입점을 선언합니다. Hello Triangle의 메인 함수에서 여러 ES 유틸리티 함수에 대한 호출을 볼 수 있습니다. `esMain`함수는 `ESContext`를 인수로 받습니다.

```c
int esMain( ESContext *esContext )
```

ESContext에는 void*인 `userData`라는 이름의 멤버 변수가 있습니다. 각 샘플 프로그램은 애플리케이션에 필요한 모든 데이터를 `userData`에 저장합니다. `ESContext`구조의 다른 요소는 헤더 파일에 설명되어 있으며 사용자 애플리케이션에서만 읽을 수 있도록 되어 있습니다. `ESContext` 구조의 다른 데이터에는 창 너비 및 높이, EGL 컨텍스트, 콜백 함수 포인터와 같은 정보가 포함됩니다.
`esMain` 함수는 사용자 데이터를 할당하고, 창을 생성하고, 그리기 콜백 함수를 초기화하는 작업을 담당합니다:

```c
esContext->userData = malloc ( sizeof( UserData ) );
esCreateWindow( esContext, "Hello Triangle", 320, 240,
ES_WINDOW_RGB );
if ( !Init( esContext ) )
 return GL_FALSE;
esRegisterDrawFunc(esContext, Draw);
```

`esCreateWindow`를 호출하면 지정된 너비와 높이의 창이 생성됩니다(이 경우 320 × 240). "Hello Triangle" 매개변수는 창 이름을 지정하는 데 사용되며, 이를 지원하는 플랫폼(Windows 및 Linux)에서는 이 이름이 창의 상단 밴드에 표시됩니다. 마지막 매개변수는 창 생성에 대한 옵션을 지정하는 비트 필드입니다. 이 경우 RGB 프레임버퍼를 요청합니다. 3장, 'EGL 소개'에서는 `esCreateWindow`가 수행하는 작업에 대해 자세히 설명합니다. 이 함수는 EGL을 사용하여 창에 첨부되는 온스크린 렌더링 표면을 생성합니다. EGL은 렌더링 서페이스와 컨텍스트를 생성하기 위한 플랫폼 독립적인 API입니다. 지금은 이 함수가 렌더링 서페이스를 생성한다고만 말하고 작동 방식에 대한 자세한 내용은 다음 장에서 다루도록 하겠습니다.

`esCreateWindow`를 호출한 후 메인 함수는 다음으로 `Init`을 호출하여 프로그램 실행에 필요한 모든 것을 초기화합니다. 마지막으로 프레임을 렌더링할 때 호출할 단순 버텍스 및 프래그먼트 셰이더 생성 35 콜백 함수인 Draw를 등록합니다. `esMain`을 종료한 후 프레임워크는 메인 루프에 진입하여 창이 닫힐 때까지 등록된 콜백 함수(Draw, Update)를 호출합니다.

## Creating a Simple Vertex and Fragment Shader

OpenGL ES 3.0에서는 유효한 버텍스와 프래그먼트 셰이더가 로드되지 않으면 지오메트리를 그릴 수 없습니다. 1장, 'OpenGL ES 3.0 소개'에서는 OpenGL ES 3.0 프로그래머블 파이프라인의 기본 사항을 다뤘습니다. 1장에서 버텍스 셰이더와 프래그먼트 셰이더의 개념에 대해 배웠습니다. 이 두 셰이더 프로그램은 버텍스의 변환과 프래그먼트의 그리기를 설명합니다. 렌더링을 수행하려면 OpenGL ES 3.0 프로그램에는 버텍스 셰이더와 프래그먼트 셰이더가 하나 이상 있어야 합니다.

Hello Triangle의 `Init`함수가 수행하는 가장 중요한 작업은 버텍스 셰이더와 프래그먼트 셰이더를 로드하는 것입니다. 프로그램에서 제공되는 버텍스 셰이더는 매우 간단합니다:

```c
char vShaderStr[] =
 "#version 300 es \n"
 "layout(location = 0) in vec4 vPosition; \n"
 "void main() \n"
 "{ \n"
 " gl_Position = vPosition; \n"
 "} \n";
```

버텍스 셰이더의 첫 번째 줄에는 사용 중인 셰이더 버전이 선언됩니다(#version 300 es는 OpenGL ES 셰이딩 언어 v3.00을 나타냅니다). 버텍스 셰이더는 하나의 입력 어트리뷰트 배열을 선언하는데, 이 배열은 vPosition이라는 네 가지 요소로 구성된 벡터입니다. 나중에 Hello Triangle의 Draw 함수는 이 변수에 배치할 각 버텍스의 위치를 전송합니다. layout(location = 0)한정자는 이 변수가 들어가는 곳이vertex attribute 0임을 나타냅니다. 셰이더는 셰이더 실행의 시작을 알리는 메인 함수를 선언합니다. 셰이더의 본문은 매우 간단합니다. `vPosition` 입력 속성을 `gl_Position`이라는 특수 출력 변수에 복사합니다. 모든 버텍스 셰이더는 `gl_Position` 변수에 위치를 출력해야 합니다. 이 변수는 파이프라인의 다음 단계로 전달되는 위치를 정의합니다. 셰이더 작성에 대한 주제는 이 책에서 다루는 내용 중 많은 부분을 차지하지만, 지금은 버텍스 셰이더가 어떻게 생겼는지에 대한 맛보기만 제공하고자 합니다. 5장, 'OpenGL ES 셰이딩 언어'에서는 OpenGL ES 셰이딩 36 2장: 헬로 트라이앵글을 다룹니다: OpenGL ES 3.0 예제 언어; 8장, '버텍스 셰이더'에서는 버텍스 셰이더를 작성하는 방법을 구체적으로 다룹니다.

예제에서 나오는 간단한 프래그먼트 셰이더:

```c
char fShaderStr[] =
 "#version 300 es \n"
 "precision mediump float; \n"
 "out vec4 fragColor; \n"
 "void main() \n"
 "{ \n"
 " fragColor = vec4 ( 1.0, 0.0, 0.0, 1.0 ); \n"
 "} \n";
```

버텍스 셰이더와 마찬가지로 프래그먼트 셰이더의 첫 번째 줄은 셰이더 버전을 선언합니다. 프래그먼트 셰이더의 다음 문은 셰이더의 실수 변수에 대한 기본 정밀도(default precision)를 선언합니다. 이 주제에 대한 자세한 내용은 5장, "OpenGL ES 셰이딩 언어"의 정밀도 한정자 섹션을 참조하십시오. 프래그먼트 셰이더는 네 가지 구성 요소로 이루어진 벡터인 단일 출력 변수 `fragColor`를 선언합니다. 이 변수에 기록된 값은 컬러 버퍼에 기록됩니다. 이 경우 셰이더는 모든 조각에 대해 빨간색(1.0, 0.0, 0.0, 1.0)을 출력합니다. 프래그먼트 셰이더 개발에 대한 자세한 내용은 9장, "텍스처링"과 10장, "프래그먼트 셰이더"에서 다룹니다. 여기서는 프래그먼트 셰이더가 어떻게 생겼는지 보여드리겠습니다. 

일반적으로 게임이나 애플리케이션에서는 셰이더 소스 스트링을 이 예제에서와 같은 방식으로 인라인으로 배치하지 않습니다. 대부분의 실제 애플리케이션에서 셰이더는 일종의 텍스트 또는 데이터 파일에서 로드된 다음 API에 로드됩니다. 그러나 단순성을 높이고 예제 프로그램을 자급자족할 수 있도록 셰이더 소스 문자열을 프로그램 코드에 직접 제공합니다.

## Compiling and Loading the Shaders

이제 셰이더 소스 코드가 정의되었으므로 셰이더를 OpenGL ES로 로드할 수 있습니다. Hello Triangle 예제의 `LoadShader`함수는 셰이더 소스 코드를 로드하고 컴파일하며 오류를 검사하는 역할을 담당합니다. 이 함수는 셰이더 객체를 반환하는데, 이 객체는 나중에 프로그램 객체에 첨부하는 데 사용할 수 있는 OpenGL ES 3.0 객체입니다(이 두 객체에 대해서는 4장의 "셰이더와 프로그램"에서 자세히 설명합니다). 로드 셰이더 함수의 작동 방식을 살펴보겠습니다. 먼저 `glCreateShader`는 지정된 유형의 새 셰이더 객체를 생성합니다.

```c
GLuint LoadShader(GLenum type, const char *shaderSrc)
{
 GLuint shader;
 GLint compiled;
 // 셰이더 오브젝트 생성
 shader = glCreateShader(type);
 if(shader == 0)
return 0;
```

셰이더 소스 코드 자체는 `glShaderSource`를 사용하여 셰이더 오브젝트에 로드됩니다. 그런 다음 셰이더는 `glCompileShader`함수를 사용하여 컴파일됩니다.

```c
// 셰이더 소스 로드
glShaderSource(shader, 1, &shaderSrc, NULL);
// 셰이더 컴파일
glCompileShader(shader);
```

셰이더를 컴파일한 후 컴파일 상태가 결정되고 생성된 모든 오류가 출력됩니다.

```c
// 컴파일 상태 확인
glGetShaderiv(shader, GL_COMPILE_STATUS, &compiled);
if(!compiled)
{
 GLint infoLen = 0;
 glGetShaderiv(shader, GL_INFO_LOG_LENGTH, &infoLen);
 if(infoLen > 1)
 {
char* infoLog = malloc(sizeof(char) * infoLen);
glGetShaderInfoLog(shader, infoLen, NULL, infoLog);
esLogMessage("Error compiling shader:\n%s\n", infoLog);
free(infoLog);
 }
 glDeleteShader(shader);
 return 0;
}
 return shader;
}
```

셰이더가 성공적으로 컴파일되면 나중에 프로그램에 첨부될 새 셰이더 객체가 반환됩니다. 이러한 셰이더 객체 함수에 대한 자세한 내용은 4장, "셰이더와 프로그램"의 첫 번째 섹션에서 다룹니다.

## Creating a Program Object and Linking the Shaders

애플리케이션이 버텍스 및 프래그먼트 셰이더에 대한 셰이더 객체를 생성한 후에는 프로그램 객체를 생성해야 합니다. 개념적으로는 프로그램 객체를 최종적으로 연계된 프로그램으로 생각할 수 있습니다. 다양한 셰이더를 셰이더 객체로 컴파일한 후에는 프로그램 객체에 attached하고 서로 링크한 다음 그려야 합니다.

 프로그램 오브젝트를 만들고 연결하는 과정은 4장, "셰이더와 프로그램"에 자세히 설명되어 있습니다. 여기서는 프로세스에 대한 간략한 개요를 제공합니다. 첫 번째 단계는 프로그램 오브젝트를 생성하고 버텍스 셰이더와 프래그먼트 셰이더를 첨부하는 것입니다.

```c
// Create the program object
programObject = glCreateProgram();
if(programObject == 0)
 return 0;
glAttachShader(programObject, vertexShader);
glAttachShader(programObject, fragmentShader);
```

마지막으로, 프로그램을 연결하고 오류를 확인합니다 :

```c
// Link the program
glLinkProgram(programObject);
// Check the link status
glGetProgramiv(programObject, GL_LINK_STATUS, &1inked);
if(!linked)
{
 GLint infoLen = 0;
 glGetProgramiv(programObject, GL_INFO_LOG_LENGTH,&infoLen);
 if(infoLen > 1)
 {
Setting the Viewport and Clearing the Color Buffer 39
char* infoLog = malloc(sizeof(char) * infoLen);
glGetProgramInfoLog(programObject, infoLen, NULL,infoLog);
esLogMessage("Error linking program:\n%s\n", infoLog);
free(infoLog) ;
 }
 glDeleteProgram(programObject) ;
 return FALSE;
}
// Store the program object
userData->programObject = programObject;
```

이 모든 단계를 거쳐 셰이더를 컴파일하고, 컴파일 오류를 확인하고, 프로그램 객체를 생성하고, 셰이더를 첨부하고, 프로그램을 링크하고, 링크 오류를 확인했습니다. 프로그램 오브젝트를 성공적으로 연결했으면 이제 렌더링에 프로그램 오브젝트를 사용할 수 있습니다! 렌더링에 프로그램 오브젝트를 사용하려면 `glUseProgram`을 사용하여 바인딩합니다.

```c
// Use the program object
glUseProgram(userData->programObject);
```

프로그램 오브젝트 핸들로 `glUseProgram`을 호출한 후 이후의 모든 렌더링은 프로그램 오브젝트에 연결된 버텍스 및 프래그먼트 셰이더를 사용하여 이루어집니다.

## Setting the ViewPort and Clearing the Color Buffer

이제 EGL로 렌더링 표면을 만들고 셰이더를 초기화 및 로드했으므로 실제로 무언가를 그릴 준비가 되었습니다. Draw 콜백 함수는 프레임을 그립니다. `Draw`에서 실행하는 첫 번째 명령은 `glViewport`로, 이 명령은 그릴 2D 렌더링 표면의 원점, 너비, 높이를 OpenGL ES에 알립니다. OpenGL ES에서 뷰포트는 모든 OpenGL ES 렌더링 작업이 최종적으로 표시될 2D 직사각형을 정의합니다.

```c
// Set the viewport
glviewport(0, 0, esContext->width, esContext->height);
```

뷰포트는 원점(x, y)과 너비와 높이로 정의됩니다. 좌표계와 클리핑에 대해서는 7장, 'Primitive Assembly and Rasterization'에서 나옵니다. 이곳에서 `glViewport`에 대해 더 자세히 다룹니다. OpenGL ES 3.0 예제 뷰포트를 설정한 후 다음 단계는 화면을 지우는 것입니다. OpenGL ES에서는 색상, 깊이, 스텐실 등 다양한 유형의 버퍼가 드로잉에 관여합니다. 이러한 버퍼에 대해서는 11장, "Fragment Operations"에서 자세히 다룹니다. Hello Triangle 예제에서는 색상 버퍼만 그려집니다. 각 프레임이 시작될 때 `glClear`함수를 사용하여 색상 버퍼를 지웁니다.

```c
// Clear the color buffer
glClear(GL_COLOR_BUFFER_BIT);
```

버퍼는 `glClearColor`로 지정한 색상으로 지워집니다. `Init` 마지막에 있는 예제 프로그램에서는 지우기 색상이 (1.0, 1.0, 1.0, 1.0)으로 설정되어 있으므로 화면이 흰색으로 지워집니다. 투명 색상은 컬러 버퍼에서 `glClear`를 호출하기 전에 애플리케이션에서 설정해야 합니다.

## Loading the Geometry and Drawing a Primitive

이제 색상 버퍼를 지우고 뷰포트를 설정하고 프로그램 객체를 로드했으므로 삼각형의 지오메트리를 지정해야 합니다. 삼각형의 꼭지점은 `vVertices`배열에 세 개의 (x, y, z) 좌표로 지정됩니다.

```c
GLfloat vVertices[] = { O.Of, 0.5f, O.Of,
-0.5f, -0.5f, O.Of,
0.5f, -0.5f, O.Of};
…
// Load the vertex data
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 0, vVertices);
glEnableVertexAttribArray(O) ;
glDrawArrays(GL_TRIANGLES, 0, 3);
```

버텍스 위치를 GL에 로드하고 버텍스 셰이더에 선언된 `vPosition`어트리뷰트에 연결해야 합니다. 기억하시겠지만 앞서 `vPosition` 변수를 입력 속성 위치 0에 바인딩했습니다. 버텍스 셰이더의 각 속성에는 부호 없는 정수 값으로 고유하게 식별되는 위치가 있습니다. 데이터를 버텍스 속성 0에 로드하려면 `glVertexAttribPointer` 함수를 호출합니다. 6장, '정점 속성, 정점 배열, 버퍼 객체'에서는 정점 속성을 로드하고 정점 배열을 사용하는 방법을 자세히 다룹니다. 

트라이앵글을 그리는 마지막 단계는 실제로 OpenGL ES에 프리미티브를 그리도록 지시하는 것입니다. 이 예제에서는 이를 위해 `glDrawArrays`함수를 사용합니다. 이 함수는 삼각형, 선 또는 스트립과 같은 프리미티브를 그립니다. 프리미티브에 대해서는 7장, "프리미티브 어셈블리 및 래스터화"에서 훨씬 더 자세히 설명합니다.

## Displaying the Black Buffer

마침내 삼각형이 프레임버퍼에 그려지는 단계에 도달했습니다. 이제 마지막 세부 사항인 프레임버퍼를 실제로 화면에 표시하는 방법이 하나 남았습니다. 이에 대해 알아보기 전에 잠시 뒤로 물러나 더블 버퍼링의 개념에 대해 알아보겠습니다. 화면에 표시되는 프레임버퍼는 픽셀 데이터의 2차원 배열로 표현됩니다. 화면에 이미지를 표시할 때 생각할 수 있는 한 가지 방법은 그림을 그릴 때 보이는 프레임버퍼의 픽셀 데이터를 업데이트하는 것입니다. 그러나 표시 가능한 버퍼에서 직접 픽셀을 업데이트하는 데에는 중요한 문제가 있습니다. 즉, 일반적인 디스플레이 시스템에서는 프레임버퍼 메모리에서 고정된 속도로 물리적 화면이 업데이트됩니다. 프레임버퍼에 직접 그리면 사용자가 표시되는 프레임버퍼에 부분적으로 업데이트된 아티팩트를 볼 수 있습니다. 이 문제를 해결하기 위해 더블 버퍼링이라는 시스템을 사용합니다. 이 방식에는 프론트 버퍼와 백 버퍼라는 두 개의 버퍼가 있습니다. 모든 렌더링은 화면에 표시되지 않는 메모리 영역에 있는 백 버퍼에서 이루어집니다. 모든 렌더링이 완료되면 이 버퍼는 전면 버퍼(또는 보이는 버퍼)와 "스왑"됩니다. 그러면 앞 버퍼가 다음 프레임의 뒷 버퍼가 됩니다. 이 기법을 사용하면 한 프레임의 모든 렌더링이 완료될 때까지 보이는 표면이 표시되지 않습니다. 이 작업은 OpenGL ES 애플리케이션에서 `eglSwapBuffers`라는 EGL 함수를 사용하여 EGL을 통해 제어됩니다(이 함수는 프레임워크에서 Draw 콜백 함수를 호출한 후 호출됨): 

```c
eglSwapBuffers(esContext->eglDisplay, esContext->eglSurface);
```

이 함수는 앞 버퍼와 뒷 버퍼를 스왑하도록 EGL에 알립니다. `eglSwapBuffers`로 전송되는 파라미터는 EGL 디스플레이와 표면입니다. 이 두 매개변수는 각각 물리적 디스플레이와 렌더링 표면을 나타냅니다. 다음 장에서는 `eglSwapBuffers`에 대해 더 자세히 설명하고 표면, 컨텍스트 및 버퍼 관리의 개념을 더 명확히 설명합니다. 지금은 버퍼를 스왑한 후 마침내 화면에 삼각형이 표시된다고 말하는 것으로 충분합니다!

## Summary

이 장에서는 화면에 하나의 삼각형을 그리는 간단한 OpenGL ES 3.0 프로그램을 소개했습니다. 이 소개의 목적은 EGL로 화면 렌더링 표면 만들기, 셰이더 및 관련 오브젝트 작업, 뷰포트 설정, 컬러 버퍼 지우기, 프리미티브 렌더링 등 OpenGL ES 3.0 애플리케이션을 구성하는 몇 가지 주요 구성 요소에 익숙해지는 것이었습니다. 이제 OpenGL ES 3.0 애플리케이션을 구성하는 기본 사항을 이해했으므로 다음 장에서 EGL에 대한 자세한 정보를 시작으로 이러한 주제를 더 자세히 살펴 보겠습니다.