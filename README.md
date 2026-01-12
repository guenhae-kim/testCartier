# Cartier Watcher

Cartier 웹사이트의 Tank Must Watch 제품 페이지를 모니터링하여, 제품의 "더 알아보기" / "백에 추가하기" 버튼 상태 변경을 감지하고 ntfy로 알림을 보내는 스크립트입니다.

## 설치

1. Python 3.8 이상이 필요합니다.

2. 의존성 설치:
```bash
pip install -r requirements.txt
```

3. Playwright 브라우저 설치:
```bash
playwright install chromium
```

## 사용법

### 기본 사용

```bash
python cartier_watcher.py
```

### ntfy 알림 설정

환경변수로 ntfy 토픽을 설정하거나, 스크립트 내에서 직접 수정할 수 있습니다:

```bash
export NTFY_TOPIC=your-topic-name
python cartier_watcher.py
```

또는 스크립트에서 직접 설정:
```python
watcher = CartierWatcher(url, ntfy_topic='your-topic-name')
```

### 정기 실행 (cron)

매 시간마다 실행하려면 crontab에 추가:

```bash
0 * * * * cd /path/to/cartier_watcher && /usr/bin/python3 cartier_watcher.py
```

## 작동 방식

1. Playwright를 사용하여 Cartier 웹사이트 페이지를 로드
2. 제품 카드에서 각 제품의 이름, 가격, 버튼 상태를 추출
3. 이전 상태(`state.json`)와 비교
4. 변경사항이 있으면 ntfy로 알림 전송
5. 현재 상태를 `state.json`에 저장

## 파일 구조

- `cartier_watcher.py`: 메인 스크립트
- `requirements.txt`: Python 의존성
- `state.json`: 제품 상태 저장 파일 (자동 생성)

## 알림 예시

- 🆕 새 제품 추가
- 🔄 버튼 상태 변경 (예: "더 알아보기" → "백에 추가하기")
- ❌ 제품 제거

## 문제 해결

### Access Denied 오류

Cartier 웹사이트가 봇을 차단하는 경우, headless 모드를 끄고 실행해보세요:

```bash
HEADLESS=false rye run python cartier_watcher.py
```

또는 환경변수로 설정:
```bash
export HEADLESS=false
rye run python cartier_watcher.py
```

### 제품을 찾지 못하는 경우

페이지 구조가 변경되어 제품을 찾지 못하는 경우, `cartier_watcher.py`의 `fetch_products()` 메서드에서 CSS 선택자를 수정해야 할 수 있습니다.
# testCartier
