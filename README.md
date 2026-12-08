# Y.B. Dashboard

Django로 만든 회원 관리 대시보드 + 게시판 웹 서비스입니다.

## 주요 기능

- **로그인 · 로그아웃 · 비밀번호 재설정** (Django 인증 시스템)
- **관리자 대시보드**: 회원 목록 조회, 계정 활성 / 비활성 전환
- **게시판**: 글 작성 · 수정 · 상세 보기, 카테고리, 댓글, 좋아요, 북마크
- **프로필 수정**, 로그인 후 권한에 따라 관리자 / 사용자 화면으로 이동

## 기술 스택

| 분야 | 기술 |
| --- | --- |
| Backend | Python · Django 5.2 |
| Database | SQLite |
| Frontend | Django Template · HTML · CSS |

## 실행 방법

```bash
cd mysite
pip install django
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

배포할 때는 환경 변수로 비밀 키를 설정하세요.

```bash
export DJANGO_SECRET_KEY="새로 만든 키"
export DJANGO_DEBUG=False
```

## 폴더 구조

```
mysite/
├─ dashboard/        # 대시보드 · 게시판 앱 (models, views, templates)
├─ mysite/           # 프로젝트 설정
└─ manage.py
```
