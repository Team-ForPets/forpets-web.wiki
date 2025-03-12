### git (커밋 규칙, 브랜치 전략, PR 규칙)
	- 커밋 규칙은 허스키에 나오는 거 참고
		- `(예시)` feat: 회원가입 API 구현
	- 이슈는 한글로, 브랜치명은 영어로, 커밋은 한글로
		- 브랜치명을 한글로 쓰면 GitHub Actions에서 에러날 수도 있다고 함
		- 브랜치 이름 : feature/[issueid]-[BE or FE]-기능 또는 페이지 (영어로)
			- `(예시)` feature/BCW-1-BE-login-api
	- PR은 2명이 승인할 시 반영

***
    
### 변수 및 메서드 그리고 클래스명
	- 클래스명
		- 파스칼 케이스
			- RequestDto
	- 변수명
		- 카멜 케이스 (줄임말X)
			- loginButton
	- 메소드명
		- 카멜 케이스 (줄임말X)
			- loginById