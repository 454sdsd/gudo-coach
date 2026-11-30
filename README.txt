구도 코치 - 직접 올리는 방법 (실시간 구도 카메라용)

Claude 링크 안에서는 카메라가 막혀 있어서, 실시간 구도 카메라는 이 폴더를
HTTPS 주소에 올렸을 때만 켜져요. 가장 쉬운 방법 두 가지:

[A] Netlify Drop (가입 후 1분)
 1. https://app.netlify.com/drop 접속 (무료 가입/로그인)
 2. 압축을 푼 gudo-coach 폴더를 통째로 화면에 끌어다 놓기
 3. 나온 https://...netlify.app 주소를 아이폰 사파리에서 열기

[B] GitHub Pages
 1. GitHub에서 새 저장소 만들기 (Public)
 2. Add file > Upload files 로 폴더 안의 파일들을 모두 올리기 (models 폴더 포함)
 3. Settings > Pages > Branch: main, / (root) > Save
 4. 1~2분 뒤 https://아이디.github.io/저장소이름/ 을 사파리에서 열기

열고 나서
 - "실시간 구도 카메라 열기"를 누르고 카메라 권한, 동작(수평계) 권한을 허용하세요.
 - 공유 > 홈 화면에 추가 하면 앱처럼 쓸 수 있어요.
 - 파일을 컴퓨터에서 바로 더블클릭(file://)하면 카메라와 모델 로딩이 안 돼요. 꼭 위처럼 올려서 쓰세요.

포함된 사물 인식 라이브러리: Human (vladmandic, MIT 라이선스, human-LICENSE.txt 참고)
