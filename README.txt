우리 네 식구 설치 안내
1. GitHub 새 저장소 family-calendar 생성. ZIP 압축을 풀고 내부 파일을 저장소 최상위에 업로드, Commit changes.
2. Settings > Pages > Deploy from a branch > main / (root) > Save. Visit site로 접속.
3. 아이폰 Safari 공유 > 홈 화면에 추가. 초기 상태는 기기별 체험 모드이며 공유되지 않습니다.
4. 실제 공유: console.firebase.google.com 에서 프로젝트 생성, 웹 앱 등록, 제공된 firebaseConfig 객체를 config.js에 입력하고 GitHub에 다시 업로드.
5. Firebase Authentication에서 이메일/비밀번호 로그인 활성화, Users에서 가족 계정 4개 생성. 각 UID를 복사.
6. Firestore Database 생성(프로덕션 모드). firestore.rules 파일의 REPLACE_UID_1~4를 실제 UID로 바꾼 뒤 Firebase 콘솔 Rules 탭에 붙여넣고 게시. 이 단계 없이 공개 규칙을 사용하지 마세요.
7. 각 가족은 동일한 GitHub Pages 주소에서 자기 계정으로 로그인. 공유 모드에서 인터넷 연결 필요. 체험 데이터는 공유 서버로 자동 이전되지 않습니다.
교대근무는 시작일과 종료일, 쉼표로 구분한 사용자 지정 근무 순서로 자동 등록합니다. 푸시 알림은 미구현입니다. 안드로이드는 Chrome 메뉴에서 앱 설치 또는 홈 화면에 추가를 선택하세요. Firebase 연동 및 실제 아이폰 테스트는 아직 수행되지 않았습니다.
