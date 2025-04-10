## 📖 목차

1. [문제 상황1: 배포 후 HTTPS API 연결 실패 이슈](#문제-상황1-배포-후-https-api-연결-실패-이슈)
2. [문제 상황2: 코인 관련 페이지 최초 로딩 시 느린 데이터 로딩 속도 이슈](#문제-상황2-코인-관련-페이지-최초-로딩-시-느린-데이터-로딩-속도-이슈)
3. [문제 상황3: 마켓 데이터 조회 시 성능 저하 이슈](#문제-상황3-마켓-데이터-조회-시-성능-저하-이슈)
4. [문제 상황4: 회원 가입 요청 시 응답 지연 이슈](#문제-상황4-회원-가입-요청-시-응답-지연-이슈)
5. [문제 상황5: Vercel 배포 환경 TypeScript 타입 검사 이슈](#문제-상황5-Vercel-배포-환경-TypeScript-타입-검사-이슈)

---


# 문제 상황1: **배포 후 HTTPS API 연결 실패 이슈**

### 1. 문제 개요

배포 후 프론트엔드와 백엔드 간의 API 통신이 차단되는 문제가 발생했습니다.

- **프론트엔드 배포 환경**: Vercel (HTTPS)
- **백엔드 배포 환경**: AWS EC2 (HTTP)
- **발생한 오류**: `Mixed Content` 에러
- **영향 범위**: 브라우저에서 백엔드 API 요청 차단

브라우저의 보안 정책에 따라 HTTPS 환경에서는 HTTP 자원을 요청할 수 없기 때문에, 프론트엔드에서 백엔드로의 API 호출이 차단되었습니다.

### **2. 오류 메시지 및 원인 분석**

브라우저 개발자 도구(DevTools)에서 확인한 에러 메시지는 다음과 같습니다.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/4c15e8dd-659d-4bfa-a1c5-2bbfe862bf8f" />


- **Mixed Content 정책**
    
    브라우저는 기본적으로 HTTPS 페이지에서 HTTP 요청을 차단합니다. 이는 보안 강화를 위한 정책으로, 공격자가 HTTP 트래픽을 가로채어 악성 코드 삽입 등의 공격을 수행할 수 있기 때문입니다.
    
- **배포 환경 불일치**
    
    프론트엔드는 HTTPS로 배포되었지만, 백엔드는 HTTP로 운영되고 있어 Mixed Content 정책에 의해 차단되었습니다.
    

### 3. 해결 및 고민 과정

| 대안 | 장점 | 단점 |
| --- | --- | --- |
| **A. 프론트엔드를 HTTP로 배포** | 간단한 해결책 | 보안 취약, 사용자 신뢰도 문제 |
| **B. 백엔드를 HTTPS로 전환** | 최적의 해결책, 보안 강화 | SSL 설정 필요, 추가 작업 발생 |

**최종적으로 백엔드를 HTTPS로 전환하기로 결정했습니다.**

### 4. 최종 해결책 : **: Nginx를 이용한 HTTPS 설정**

<img width="256" alt="image" src="https://github.com/user-attachments/assets/0d7b3f31-cf46-4faf-9241-1e812e614979" />


▶️ **Step 1. 도메인 구입 및 설정**

> domain: [https://coing.store/](https://coing.store/)
> 

가비아, Route53 등에서 도메인을 구입하고, AWS EC2의 Public IP로 향하게 레코드를 생성합니다. 

이렇게 하면 `http://[domain].com` 주소로 EC2에 접근할 수 있습니다.

▶️ **Step 2. Nginx를 활용한 Reverse Proxy 설정**

**Nginx 개념**

- **웹 서버이자 리버스 프록시(Reverse Proxy)** 기능을 제공하는 소프트웨어
- HTTPS 종료(SSL Termination), 부하 분산, 정적 파일 서빙 등을 지원
- **프록시(Reverse Proxy)**는 외부 요청을 대신 받아 백엔드 서버로 전달하고 응답을 반환하는 역할 수행

> Nginx가 설치되어 있지 않다면 다음 명령어를 따라 Nginx를 설치할 수 있습니다.
> 
> 
> ```bash
> sudo apt update
> sudo apt install nginx
> # nginx 구동상태 확인
> sudo systemctl status nginx
> ```
> 

ubuntu에서 nginx 설정파일은 기본적으로 `/etc/nginx/` 경로에 위치해 있습니다. 설정 파일을 작성하는 디렉토리 `/etc/nginx/sites-available/` 에 원하는 설정파일을 생성합니다. 파일을 작성한 후 심볼릭 링크로 연결하는 방식(`/sites-enabled/`)으로 활성화합니다.

```bash
sudo vim /etc/nginx/sites-available/test.conf
sudo ln -s /etc/nginx/sites-available/test.conf /etc/nginx/sites-enabled/
```

```bash
# /etc/nginx/sites-avaibale/test.conf

# 80포트 -> 8080포트로 Redirecting
server {
    listen 80;
    listen [::]:80;

    server_name coing.store;

    location / {
         proxy_pass http://coing.store:8080;
    }
}

# https 등록
server {
        ssl on;
        listen 443 ssl;
        server_name coing.store;
        
        location / {
         	proxy_pass http://coing.store:8080;
        	proxy_set_header Host $host;
        	proxy_set_header X-Real-IP $remote_addr;
        	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # WebSocket 관련 헤더 추가
        	proxy_http_version 1.1;
        	proxy_set_header Upgrade $http_upgrade;
        	proxy_set_header Connection "Upgrade";
        }
}
```

해당 설정 파일을 적용합니다.

```bash
# nginx의 설정 파일에 오류가 없는지 검사
sudo nginx -t 

# nginx 설정 reload(활성화 또는 비활성화)
sudo systemctl reload nginx
```

**▶️ Step 3. Let's Encrypt를 활용한 SSL 인증서 적용**

[Let's Encrypt](https://letsencrypt.org/ko/)에서는 인증서를 무료로 발급해주고 있고 SSL 인증서 설치 및 환경설정을 편리하게 해주는 Certbots를 제공해줍니다.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/93ce4b9b-833d-4e2d-bdea-e8bd2442aa1c" />



```bash
# certbot을 설치하기 위한 snap을 설치합니다
sudo apt update
sudo apt install snapd

# certbot을 설치합니다.
sudo snap install --classic certbot
```

설치를 완료한 후, SSL 인증서를 발급받습니다.

```bash
# certbot을 nginx에 연결하기
sudo certbot --nginx
```

발급이 완료되면 작성했던 파일 `test.conf`에 certbot이 SSL 인증서를 적용한 모습을 확인할 수 있습니다.

```bash
# /etc/nginx/sites-avaibale/test.conf

# 80포트 -> 8080포트로 Redirecting
server {
    listen 80;
    listen [::]:80;

    server_name coing.store;

    location / {
         proxy_pass http://coing.store:8080;
    }
}

# https 등록
server {
        ssl on;
        listen 443 ssl;
        server_name coing.store;
		    ssl_certificate /etc/letsencrypt/live/coing.store/fullchain.pem; # managed by Certbot
		    ssl_certificate_key /etc/letsencrypt/live/coing.store/privkey.pem; # managed by Certbot
        
        location / {
         	proxy_pass http://coing.store:8080;
        	proxy_set_header Host $host;
        	proxy_set_header X-Real-IP $remote_addr;
        	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # WebSocket 관련 헤더 추가
        	proxy_http_version 1.1;
        	proxy_set_header Upgrade $http_upgrade;
        	proxy_set_header Connection "Upgrade";
        }
}
```

**▶️ Step 4. EC2 보안 그룹 설정**

AWS EC2의 보안 그룹(인바운드 규칙)에 443(HTTPS) 포트를 열어야 합니다.

**▶️ Step 5. Spring boot 서버 백그라운드 실행**

nohup 및 disown을 이용한 서버 지속 실행 명령어를 실행합니다.

```bash
# 서버 실행
nohup doppler run -- java -jar coing-0.0.1-SNAPSHOT.jar > coing.log 2>&1 &
disown -h

# 실시간 로그 확인
tail -n 100 coing.log # 최근 100줄
tail -f coing.log | grep --color -E "ERROR|WARN|Exception" # 오류 메시지만 필터링
```

**▶️ (선택) Step 6. SSL 인증서 갱신 자동화**

Let's Encrypt에서 발급해주는 인증서는 무료 인증서로 3개월의 유효기간을 가지고 있습니다. 

<img width="586" alt="image 2" src="https://github.com/user-attachments/assets/c98367be-9a67-430b-99e6-a4ec1d3bd201" />


crontab과 certbot을 이용하여 인증서를 주기적으로 자동갱신하는 설정을 했습니다. 스케줄링을 위해 crontab에 작업을 등록합니다.

```bash
# crontab 열기
sudo crontab -e 

# 마지막줄에 해당 명령어를 추가해고 저장하면 매월 1일 오후 12시에 인증서가 갱신됩니다.
0 0 12 * * /usr/bin/certbot renew --renew-hook="sudo systemctl restart nginx"
```

### 5.  결과 및 성능 분석

| 항목 | 문제 해결 전 | 문제 해결 후 |
| --- | --- | --- |
| **API 호출 성공률** | 0% (모든 요청 차단) | 99.9% 이상 |
- 브라우저에서 Mixed Content 경고 없이 서버 API를 호출할 수 있게 되었고, Vercel(HTTPS) → EC2(HTTPS)로 통신을 성공했습니다.
- WebSocket 연결도 `Upgrade` 및 `Connection` 헤더 설정으로 정상적으로 핸드셰이크가 진행되어 실시간 통신이 문제없이 이루어졌습니다.

### 6. 추가 개선점

- **CloudFront + ACM 적용 검토**: AWS의 CloudFront와 ACM을 이용한 SSL 관리.
- **로그 모니터링**: Nginx 로그 및 CloudWatch 활용.

### 7. References

- [Velog.io AWS Http Https 리다이렉트 (무료)](https://velog.io/@junho5336/AWS-Http-Https-%EB%A6%AC%EB%8B%A4%EC%9D%B4%EB%A0%89%ED%8A%B8-%EB%AC%B4%EB%A3%8C)

---

# 문제 상황2: **코인 관련 페이지 최초 로딩 시 느린 데이터 로딩 속도 이슈**

### 1. 문제 개요

코인 데이터를 불러오는 페이지 최초 로딩 시 데이터 로딩 속도가 느린 문제가 발생했습니다.

### 2. 원인 분석

**업비트 서버에서 데이터를 받아올 때마다** 스프링 서버에서 해당 데이터를 가공 및 클라이언트에게 웹소켓 형태로 전달하고 있었습니다.

서버
```java
public void updateTicker(Ticker ticker) {
	Market market = marketService.getCachedMarketByCode(ticker.getCode());
	TickerDto dto = TickerDto.from(ticker, market);
	tickerCache.put(ticker.getCode(), dto);
	publish(dto);
}

public void publish(TickerDto dto) {
	String market = dto.code();
	long now = System.currentTimeMillis();
	long lastSent = lastSentTime.getOrDefault(market, 0L);

	if (now - lastSent >= THROTTLE_INTERVAL_MS) {
		messagingTemplate.convertAndSend("/sub/coin/ticker/" + market, dto);
		lastSentTime.put(market, now);
	}
}
```

클라이언트
```typescript
export default function Page() {
  return (
    <>
      <WebSocketProvider
        subscriptions={[{ type: 'ticker' }, { type: 'trade' }, { type: 'orderbook' }]}
      >
        <ClientPage />
      </WebSocketProvider>
    </>
  );
}

export default function ClientPage() {
  const { tickers, trades, orderbooks } = useWebSocket();
  ...
}
```
- 업비트에서 받아오는 데이터의 전송 주기가 카테고리(현재가/호가/체결가) 별로 모두 달랐고, 주기가 긴 경우(~9초)도 있고 짧은 경우(~1초)도 있었습니다.
- 클라이언트에서 페이지 이동 시마다 관련 코인에 대한 구독을 다시 진행합니다. (구독을 진행한 시점 이후부터 데이터를 받아옵니다.)
- 결과적으로 페이지 최초 접근 시 코인 데이터가 즉시 표출되지 않고 웹소켓에서 전달한 이후에 표출되는 문제가 발생했습니다.

### 3. 해결 및 고민 과정

문제를 해결하기 위해 2가지 방식을 고려했습니다.

1. 웹소켓 데이터 전송 주기 조정
    - 업비트에서 받아오는 데이터를 캐싱
    - 캐싱된 데이터를 서버에서 전송하는 주기를 짧게 설정(스케줄링 방식)
    - 업비트에서 데이터를 받아올 때마다 전송하는 것이 아닌 서버에서 캐싱된 데이터를 더 짧은 주기로 전송
2. 페이지 최초 접근 시 API 호출
    - 서버는 업비트에서 받아오는 데이터를 캐싱
    - 프론트엔드에서 처음 컴포넌트를 마운트할 시 api 요청
    - 이후 웹소켓으로 데이터를 받아 갱신

**장단점**

1. 웹소켓 데이터 전송 주기 조정
    
    장점
    
    - 클라이언트 로직을 변경하지 않아도 됨
    - 별도의 API호출을 하지 않아도 됨
    
    단점
    
    - 웹소켓 데이터 전송 주기가 빠르면 네트워크 부하 및 메시지 브로커 부담
2. 페이지 최초 접근 시 API 호출
    
    장점
    
    - 웹소켓 데이터 전송 주기를 변경하지 않으므로 이로 인한 부하가 커지지 않음
    
    단점
    
    - 별도로 API호출을 해줘야 함

### 4. 최종 해결책

> 페이지 최초 접근 시 API 호출
> 

웹소켓 주기를 짧게 하면 지속적으로 서버 부하가 증가하고, 이를 받아서 처리하는 클라이언트도 부하가 증가하지만, API 방식은 일회성 호출이므로 상대적으로 서버 부하도 덜하고 클라이언트의 부하도 덜할 것으로 판단했습니다.

페이지 최초 접근 시 API 호출을 해서 데이터를 받아오고, 이후 웹소켓으로 받은 데이터로 갱신합니다.

### 5. 코드

**클라이언트 코드**
```typescript
export default function Ticker({ market, ticker }: TickerProps) {
  const isMounted = useRef(false);
  const [currentTicker, setCurrentTicker] = useState<TickerDto | null>(null);

  // 마운트 시 Ticker 데이터가 없으면 API 요청
  useEffect(() => {
    async function fetchTicker() {
      try {
        const response = await fetch(`${process.env.NEXT_PUBLIC_API_URL}/api/ticker/${market}`);

        if (!response.ok) {
          throw new Error('Ticker 데이터를 불러오는 중 오류 발생');
        }

        const data: TickerResponse = await response.json();
        setCurrentTicker(data.ticker);
      } catch (err) {
        console.error('Ticker 데이터를 불러오는 중 오류 발생:', err);
      } finally {
        isMounted.current = true;
      }
    }

    fetchTicker();
  }, []);

  // `ticker` 업데이트 감지하여 상태 반영
  useEffect(() => {
    if (!isMounted.current) return;

    if (ticker) {
      setCurrentTicker(ticker);
    }
  }, [ticker]);
  
  ...
}
```

**서버 코드**
```java
@Service
@RequiredArgsConstructor
public class TickerService {

	@Value("${upbit.trade.uri}")
	private String UPBIT_TRADE_URI;

	private final MessageUtil messageUtil;
	private final MarketService marketService;
	private final SimpMessageSendingOperations messagingTemplate;
	private final RestTemplate restTemplate;
	private final Map<String, TickerDto> tickerCache = new ConcurrentHashMap<>();
	private final Map<String, Long> lastSentTime = new ConcurrentHashMap<>();
	private static final long THROTTLE_INTERVAL_MS = 200;

	public TickerDto getTicker(String market) {
		return Optional.ofNullable(tickerCache.get(market)).orElseThrow(() -> new BusinessException(
			messageUtil.resolveMessage("ticker.not.found"),
			HttpStatus.NOT_FOUND));
	}

	public List<TickerDto> getTickers(List<String> markets) {
		return tickerCache.entrySet()
			.stream()
			.filter(e -> markets.contains(e.getKey()))
			.map(Map.Entry::getValue)
			.collect(Collectors.toList());
	}

	...
	
	/**
	 * WebSocket을 통해 실시간 Ticker 데이터 publish
	 */
	public void publish(TickerDto dto) {
		String market = dto.code();
		long now = System.currentTimeMillis();
		long lastSent = lastSentTime.getOrDefault(market, 0L);

		if (now - lastSent >= THROTTLE_INTERVAL_MS) {
			messagingTemplate.convertAndSend("/sub/coin/ticker/" + market, dto);
			lastSentTime.put(market, now);
		}
	}
}
```

### 6. 결과 및 성능 분석

웹소켓만으로 데이터를 받아오는 경우, 아래 결과처럼 페이지 접근 시 약 9초 이후 Ticker 데이터를 받은 것을 확인할 수 있습니다.

![image](https://github.com/user-attachments/assets/a7c569f0-7eee-48f5-97e1-71ee7d5d30db)

페이지 이동 시 API로 데이터를 받도록 수정 후 페이지 접근 시 API요청 후 Ticker 데이터를 1.26ms 만에 받은 것을 확인할 수 있습니다.

![image](https://github.com/user-attachments/assets/ded80d34-1d2e-4675-91fb-87de58a068dc)
![image](https://github.com/user-attachments/assets/ebdb4438-629d-461a-92b3-17f3a4a42ffd)

|항목|문제 해결 전|문제 해결 후|
|---|---------|---------|
|데이터 로딩 속도|~ 약 9초|약 13ms|

### 7. 추가 개선점

- 호가 데이터의 경우, API 방식으로 적용했을 때 응답 시간이 다른 데이터에 비해 느림.
이에 대한 원인을 파악하고 응답 속도를 개선

---

# 문제 상황3: **마켓 데이터 조회 시 성능 저하 이슈**

### 1. 문제 개요

코인 대시보드 페이지에서 마켓 조회 횟수 증가에 따른 성능 저하 문제가 발생했습니다.

### 2. 원인 분석

초기 구현 방식은 DB에서 마켓 목록을 직접 조회하는 방식이었습니다.

```kotlin
public Page<Market> getAllMarkets(Pageable pageable) {
	log.info("[Market] Get all market list");
	return marketRepository.findAll(pageable);
}

public Page<Market> getAllMarketsByQuote(String type, Pageable pageable) {
	log.info("[Market] Get all market list by quote currency");
	return marketRepository.findByCodeStartingWith(type, pageable);
}
```

- 사용량 증가에 따라 동일한 쿼리가 자주 호출되어 **DB read 성능 저하 발생**

- 마켓 데이터는 자주 바뀌지 않음에도 불구하고 **매 요청마다 DB를 불필요하게 조회**

### 3. 해결 및 고민 과정

- 마켓 목록은 비교적 정적 데이터이며, 6시간 주기로만 갱신됨

- 마켓 목록은 대시보드 접속, 페이지 변경 등의 경우마다 매우 잦게 요청됨

위 두 가지 사항을 고려할 때 마켓 목록을 매번 DB에서 불러오는 것은 비효율적이라는 결론을 내렸습니다. 따라서 캐싱 계층을 도입하여 데이터베이스 접근 빈도를 줄이는 방안을 검토했습니다.

### 4. 최종 해결책

최종적으로 아래와 같은 구조로 시스템을 개선하였습니다.

- 6시간 간격으로 업비트 API를 호출하여 최신 마켓 데이터 수집

- 수집한 데이터를 DB에 저장함과 동시에 `Map<String, Market>` 형태로 캐싱

- 일반 사용자 요청은 모두 캐시에서 조회하여 필터링 및 페이지네이션 수행

- 캐시가 비어 있거나 API 호출 실패 시에는 DB를 fallback 소스로 활용

### 5. 코드

**MarketService.kt**
```kotlin
@Transactional
@Scheduled(initialDelay = 0, fixedRate = 6 * 60 * 60 * 1000)
fun updateMarketList() {
	val markets = fetchAndUpdateCoins()
	marketCacheService.updateMarketCache(markets)
}

private fun fetchAndUpdateCoins(): List<Market> {
	return try {
		val markets = marketDataPort.fetchMarkets()
		marketRepository.saveAll(markets)
		log.info("[Market] Market list updated.")
		markets
	} catch (e: Exception) {
		log.error("[Market] Error updating: ${e.message}. Falling back to DB.")
		marketRepository.findAll()
	}
}

fun getAllMarketsByQuote(
	principal: CustomUserPrincipal?,
	type: String,
	pageable: Pageable
): Page<MarketResponseDto> {
	log.info("[Market] Get all market list by quote currency")

	val filtered = getCachedMarketList().filter { it.code.startsWith(type) }

	val bookmarkedMarkets: Set<String> = principal?.let {
		bookmarkRepository.findByUserIdAndQuote(it.id, type)
			.map { bookmark -> bookmark.market.code }
			.toSet()
	} ?: emptySet()

	val responseList = filtered.map { market ->
		MarketResponseDto.of(market, bookmarkedMarkets.contains(market.code))
	}

	return PageUtil.paginate(responseList, pageable)
}

fun getCachedMarketList(): List<Market> {
	return marketCacheService.getCachedMarketMap()
		.values
		.sortedBy { it.code }
}
```

**MarketCacheService.kt**
```kotlin
@CachePut(value = ["markets"])
fun updateMarketCache(markets: List<Market>): Map<String, Market> {
	log.info("[MarketCacheService] Updating cache with {} markets", markets.size)
	return markets.associateBy { it.code }
}

@Cacheable(value = ["markets"])
fun getCachedMarketMap(): Map<String, Market> {
	return marketRepository.findAll().associateBy { it.code }
}
```

### 6. 결과 및 성능 분석

1. DB 쿼리 수 감소

    - 대시보드 페이지 진입 시 더 이상 `SELECT * FROM market ···` 쿼리가 반복되지 않습니다.
    - 마켓 관련 API 사용량이 늘어도 서버 성능이 저하되지 않습니다.

2. API 안정성 확보

    - 외부 API 호출 실패 시에도 DB를 통해 복구 가능합니다.
    - 캐시 미초기화 상태에서도 일정 수준의 데이터를 보장합니다.

### 7. 추가 개선점

- 캐시 저장소 변경

    - 현재 `Caffeine Cache`를 사용 중이기 때문에, 수평 확장 환경에서도 일관성을 유지하기 위해 `Redis` 등 외부 캐시로의 전환을 고려할 수 있습니다.

- 캐싱 구조 변경

    - 기존의 `code`를 key로 하는 `Map<String, Market>` 형태가 아닌 `quote`를 key로 하는 `Map<String, List<Market>> 형태로 재구성 시, 필터링 효율이 증가할 수 있습니다.
---
# 문제 상황4: **회원 가입 요청 시 응답 지연 이슈**

## 1. 문제 개요

### 🔎 문제 상황  
회원 가입 요청 시, 인증 이메일을 전송하는 과정이 **동기적으로 처리**되어, 이메일 발송이 완료될 때까지 회원 가입 응답이 지연되고 있음.  
이로 인해 **사용자 경험 저하 및 서버 응답 시간 증가** 발생.

---

## 2. 원인 분석

- **동기 처리로 인한 지연**  
  회원 가입 로직 내에서 이메일 전송이 동기 실행 → 완료 시까지 대기 필요.

- **외부 메일 서버 의존성**  
  SMTP 서버와의 통신으로 인해 네트워크 지연 시 전체 응답 지연.

- **트랜잭션 결합**  
  회원가입과 이메일 전송이 하나의 트랜잭션에 묶여 있어, 하나가 지연되면 전체 응답이 지연됨.

---

## 3. 해결 및 고민 과정

- **비동기 처리 전환 고민**  
  이메일 발송을 백그라운드에서 처리하여, 회원 가입 로직을 빠르게 마무리하는 방향 검토.

- **@Async 애노테이션 활용**  
  Spring의 `@Async`를 이용해 이메일 전송을 별도 스레드로 분리.

- **트랜잭션 분리 고민**  
  이메일 전송 실패 시에도 회원가입이 영향을 받지 않도록 분리 설계.

- **설정 및 테스트 진행**  
  `@EnableAsync` 설정 추가, 커스터마이즈된 Executor 설정도 테스트함.

---

## 4. 최종 해결책

- **비동기 이메일 전송 구현**  
  회원 가입 응답과 동시에 인증 이메일은 백그라운드에서 전송.

- **트랜잭션 분리**  
  회원 가입(DB 저장)과 이메일 전송은 별도 트랜잭션으로 처리 → 이메일 실패 시에도 가입은 정상 처리.

- **설정 반영**  
  `@EnableAsync`를 통해 `@Async` 애노테이션이 정상 동작하도록 설정.

---

## 5. 코드 예시

### ✅ Async 설정

```java
// AsyncConfig.java
@Configuration
@EnableAsync
public class AsyncConfig {
    // 필요 시 Executor 커스터마이징
}
```

### ✅ 이메일 서비스 (비동기 처리)

```java
@Async
@Transactional
public void sendVerificationEmail(User user) {
    String token = Ut.AuthTokenUtil.createEmailVerificationToken(jwtSecretKey, user.getId());
    try {
        emailSenderService.sendEmailVerificationMessage(user.getEmail(), token);
        log.info("인증 이메일 전송 성공: {}", user.getEmail());
    } catch (Exception e) {
        log.error("인증 이메일 전송 에러: {}", user.getEmail(), e);
        throw new BusinessException(...);
    }
}
```

### ✅ 이메일 발송 서비스

```java
public void sendEmailVerificationMessage(String recipientEmail, String token) throws MessagingException {
    MimeMessage message = createEmailVerificationMail(recipientEmail, token);
    try {
        javaMailSender.send(message);
        log.info("인증 이메일 전송 성공: {}", recipientEmail);
    } catch (MailException e) {
        log.error("인증 이메일 전송 에러: {}", recipientEmail, e);
        throw new BusinessException(...);
    }
}
```

### ✅ 토큰 유틸 클래스

```java
public static String createEmailVerificationToken(String secretKey, UUID userId) {
    Map<String, Object> claims = new HashMap<>();
    claims.put("id", userId.toString());
    int expireSeconds = 600; // 10분
    return Ut.Jwt.createToken(secretKey, expireSeconds, claims);
}
```

---

## 6. 결과 및 성능 분석

- ✅ **회원 가입 응답 개선**  
  이메일 전송을 기다리지 않아 응답 속도 향상

- ✅ **사용자 경험 향상**  
  비밀번호 재설정 요청 시에도 빠른 피드백 제공

- ✅ **트랜잭션 안정성 확보**  
  `@Transactional`로 데이터 무결성을 보장하며, 실패 시 적절한 예외 처리 가능

---

## 7. 추가 개선점

- 🔁 **재시도 로직 구현**  
  메일 발송 실패 시 일정 횟수 재시도하여 안정성 확보

- 📈 **모니터링 및 로깅 강화**  
  비동기 작업 상태, 메일 전송 성공/실패 건수를 추적 가능하게

- 🔐 **보안 강화**  
  토큰의 만료 시간, 클레임 설계, 비밀키 보관 정책 재검토

- 📨 **이벤트 기반 아키텍처 고려**  
  추후에는 이메일 발송을 이벤트 큐 기반 구조로 변경 고려 (ex. Kafka, RabbitMQ 등)

---

# 문제 상황5: **Vercel 배포 환경 TypeScript 타입 검사 이슈**

## 1. 문제 개요

### ❗ 문제 상황  
Vercel로 애플리케이션을 배포할 때, TypeScript의 엄격한 타입 검사로 인해 API 응답에서 `data`가 `undefined`일 가능성을 경고하는 에러가 발생함.  
구체적으로, **34번째 줄의 `data.detail!` 접근 부분**에서 문제가 발생.

---

## 2. 원인 분석

- **타입 안전성 강화**  
  Vercel 환경은 개발 빌드보다 **더 엄격한 타입 검사 및 런타임 검증**을 수행함.

- **API 응답 불확실성**  
  `data` 혹은 `data.detail`이 항상 존재한다고 보장할 수 없기 때문에 TypeScript는 이를 `undefined`로 판단 가능.

- **비검증된 non-null 단언(`!`) 사용**  
  `data.detail!`처럼 강제로 단언할 경우, 런타임에서 `undefined`에 접근하는 예외 발생 가능성 존재.

---

## 3. 해결 및 고민 과정

### 🔍 문제 인식  
Vercel 빌드 시 `data is possibly undefined` 타입 에러 발생 확인.

### 🔧 기존 접근  
`data`가 항상 있다고 가정하고 `data.detail!`로 직접 접근.

### 💡 대안 검토

- **조건문 사용**
  ```ts
  if (data && data.detail) {
    // 접근
  }
  ```

- **옵셔널 체이닝 사용**
  ```ts
  data?.detail
  ```

### ✅ 선택한 해결책  
조건문 또는 옵셔널 체이닝을 통해 값 존재 여부 확인 후 `JSON.parse` 실행 → **타입 에러 해소 + 런타임 안정성 확보**

---

## 4. 최종 해결책

API 응답값이 항상 정의되지 않을 수 있으므로, 존재 여부를 확인한 뒤 안전하게 처리하도록 수정함.  
**조건문 사용 방식**을 선택

---

## 5. 코드 예시

### ✅ 조건문을 활용한 해결 방식

```ts
export async function refreshTokens(request: NextRequest) {
  try {
    const response = await client.POST('/api/auth/refresh', {
      headers: {
        cookie: request.headers.get('cookie') ?? '',
      },
    });

    if (response.error) {
      return { ok: false, data: null };
    }

    const data = response.data;
    const setCookieHeaders = response.response.headers.getSetCookie();

    let newAccessToken = null;
    if (data && data.detail) {
      try {
        const parsedData = JSON.parse(data.detail);
        newAccessToken = parsedData.accessToken;
      } catch (error) {
        console.error('JSON 파싱 오류:', error);
      }
    } else {
      console.error('data 혹은 data.detail이 정의되어 있지 않습니다.');
    }

    return {
      ok: true,
      data: {
        newAccessToken,
        setCookieHeaders,
      },
    };
  } catch (err) {
    console.error('refreshTokens error:', err);
    return { ok: false, data: null };
  }
}
```

### ✅ 옵셔널 체이닝 + 기본값 사용 예시

```ts
let newAccessToken = null;
try {
  const parsedData = JSON.parse(data?.detail ?? '{}');
  newAccessToken = parsedData.accessToken;
} catch (error) {
  console.error('JSON 파싱 오류:', error);
}
```

---

## 6. 결과 및 성능 분석

- ✅ **에러 해결**  
  TypeScript의 `'data is possibly undefined'` 경고 해소.

- ✅ **안정성 확보**  
  `undefined` 응답 시도에도 안전하게 처리되어 런타임 오류 발생 위험 최소화.

- ✅ **성능 영향 없음**  
  조건문 및 옵셔널 체이닝은 성능에 거의 영향을 주지 않음.

---

## 7. 추가 개선점

- 🧾 **명시적 타입 선언**  
  API 응답 구조를 `interface` 등으로 명시하여 사전 에러 예방.

- 📋 **에러 핸들링 강화**  
  비정상 응답 대응 로깅 또는 사용자 피드백 로직 도입.

- 🧪 **테스트 케이스 작성**  
  다양한 응답 케이스를 커버하는 단위 테스트 작성 → 안정성 확보.

- ⚙️ **환경 설정 점검**  
  `tsconfig.json` 등의 타입 검사 설정을 로컬/배포 환경에서 일관되게 유지.

---

