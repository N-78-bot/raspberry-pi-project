# Raspberry Pi SNS Platform

라즈베리파이 위에서 동작하는 SNS 웹 플랫폼. Lighttpd + CGI + Flask 스택을 Linux 환경에서 직접 구성하고, Twitter 유사 소셜 기능을 구현했습니다.

## 구현 기능

**인증 / 계정**
- 회원가입, 로그인, 세션 기반 인증 (Werkzeug 패스워드 해싱)
- 팔로우 / 언팔로우 (셀프 팔로우 방지)

**소셜 기능**
- 트윗 작성·삭제, 좋아요, 리트윗
- 해시태그 파싱 및 태그별 타임라인
- 멘션, 답글(Reply)
- DM (1:1 메시지)
- 알림 (좋아요·팔로우·멘션 이벤트)

**탐색**
- 전체 유저 목록 / 유저 상세 프로필
- 해시태그·키워드 검색
- 트렌딩 (해시태그 집계)

## 기술 스택

| 레이어 | 기술 |
|--------|------|
| 웹 서버 | Lighttpd + CGI |
| 애플리케이션 | Python 3, Flask |
| ORM / DB | SQLAlchemy, SQLite |
| 인증 | Flask-Login, Werkzeug |
| 폼 검증 | WTForms |

## 프로젝트 구조

```
├── app.py              # Flask 앱 (라우팅, 모델, 비즈니스 로직)
├── app_additions.py    # 확장 모델 (Like, Retweet, Reply, Bookmark, Message)
├── templates/          # Jinja2 HTML 템플릿
│   ├── base.html
│   ├── dashboard.html  # 타임라인
│   ├── profile.html
│   ├── messages.html
│   └── ...
├── static/             # CSS, JS, 이미지
└── web-tests/          # CGI 테스트 스크립트, HTML 프로토타입
```

## 로컬 실행

```bash
python3 -m venv venv
source venv/bin/activate
pip install flask flask-sqlalchemy flask-wtf flask-login werkzeug

python3 app.py
# http://localhost:5000
```

## 핵심 설계 포인트

- **Many-to-Many 팔로우**: `followers` 연관 테이블로 자기참조 관계 구현
- **해시태그 파싱**: 트윗 저장 시 정규식으로 `#tag` 추출 → `Hashtag` 테이블 동기화
- **타임라인 쿼리**: 팔로잉 목록의 트윗을 `created_at DESC` 정렬로 집계
- **패스워드 보안**: Werkzeug `generate_password_hash` / `check_password_hash` 적용
