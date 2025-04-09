### PDF
[Coing API.pdf](https://github.com/user-attachments/files/19668112/Coing.API.pdf)

# API 개요
![image](https://github.com/user-attachments/assets/3821f15b-6e3c-4099-8406-c04353f39f2d)
![image](https://github.com/user-attachments/assets/776c9a6e-96cc-461e-a9c1-71ccaf159345)

# API 상세
## BookMark API
### /api/bookmark
![image](https://github.com/user-attachments/assets/c6de7430-e5a6-4476-a156-90dc0ffa0e83)

### /api/bookmarks/{quote}
![image](https://github.com/user-attachments/assets/f9e38b6c-b789-43f5-a819-c020507c1d7c)

### /api/bookmark/{marketCode}
![image](https://github.com/user-attachments/assets/9ff82d1b-9f39-4e09-8452-2d3751bad8fd)

## Admin API
### /api/admin/reported-messages
![image](https://github.com/user-attachments/assets/d26ae93e-2e92-46cf-9a71-62613c54ee83)
![image](https://github.com/user-attachments/assets/aab006a2-bace-43d9-90e9-7485caaa6145)

## Candle API
### /api/candles/{market}/{type}
![image](https://github.com/user-attachments/assets/56822121-982d-4cd5-9020-b7bba1cee1bb)

## ChatReport API
### /api/chat/messages/{messageId}/report
![image](https://github.com/user-attachments/assets/2f59f35d-27d3-4a4e-9b0b-abb679a361fc)
![image](https://github.com/user-attachments/assets/834b488b-5b17-4ef5-bdf3-51623a568c24)

## Chat API
### /api/chat/rooms/{marketCode}/messages
![image](https://github.com/user-attachments/assets/746083f6-c990-4b3e-9dd2-cb06d5dd4a37)

## Trade API
### /api/trade/{market}
![image](https://github.com/user-attachments/assets/9360cb8d-1117-4f5a-83b7-65ea18079353)

## Market API
### /api/market/refresh
![image](https://github.com/user-attachments/assets/788f2254-21a5-4c18-924f-b4312b516769)

### /api/market
![image](https://github.com/user-attachments/assets/525959b7-194a-4de1-aad6-05de35a45dfd)

### /api/market/{code}
![image](https://github.com/user-attachments/assets/ff82671b-54f4-400b-b456-69875c6a09a0)

## User API
### /api/auth/social-login/redirect
![image](https://github.com/user-attachments/assets/cd7019ba-2bf1-4a11-9054-407863d52649)

### /api/auth/social-login/quit
![image](https://github.com/user-attachments/assets/0ee93048-c52f-4705-9dd9-1b98525b87c2)

### /api/auth/signup
![image](https://github.com/user-attachments/assets/0e709850-e426-45fe-95fb-e274dd616f7e)

### /api/auth/resend-email
![image](https://github.com/user-attachments/assets/4ad94e9b-d027-442c-8fcb-d2eee29d7a84)

### /api/auth/refresh
![image](https://github.com/user-attachments/assets/e058218d-b3aa-4d64-a9df-d83b2fd80cac)

### /api/auth/password-reset/request
![image](https://github.com/user-attachments/assets/2b5f8a7a-f29a-4d03-ab94-c45756aebea6)

### /api/auth/password-reset/confirm
![image](https://github.com/user-attachments/assets/b7c47802-e966-4871-98a7-890a2a358e46)

### /api/auth/logout
![image](https://github.com/user-attachments/assets/46ff4f30-742c-42eb-ae21-057c4efc38ca)

### /api/auth/login
![image](https://github.com/user-attachments/assets/532d52c8-92a5-4cac-86cc-c47a61305089)
![image](https://github.com/user-attachments/assets/3ef724eb-2fec-4b4f-840b-d47837e52448)

### /api/auth/verify-email
![image](https://github.com/user-attachments/assets/614b5a20-ba07-46ec-8ebe-d693c1f120c1)

### /api/auth/is-verified
![image](https://github.com/user-attachments/assets/16fdf05a-cbf6-473b-a182-6556da9b6ac5)

### /api/auth/info
![image](https://github.com/user-attachments/assets/10f5633c-c83a-4845-8172-fc23b3cf8a79)

### /api/auth/signout
![image](https://github.com/user-attachments/assets/4542444e-c689-44d7-9c0f-535f442bbbb1)
![image](https://github.com/user-attachments/assets/0b0eda6e-0bfc-437c-be10-4ec9354640a3)

## Ticker API
### /api/ticker
![image](https://github.com/user-attachments/assets/36f7ffab-67b4-4d52-aeea-abe7e41aa498)

### /api/ticker/{market}
![image](https://github.com/user-attachments/assets/056e14cb-fd00-4622-8f06-30fa162ca4d1)

## Push API
### /api/push/subscribe
![image](https://github.com/user-attachments/assets/11922f87-0138-4f86-b8ec-56fa6c72af9a)

## News API
### /api/news
![image](https://github.com/user-attachments/assets/a34372d7-2129-4461-84f9-5f37a25e4e5f)

---

# Websocket 명세

## Websocket Connection

- **Endpoint**: `/websocket`
- **Protocol**: STOMP over WebSocket
- **CORS**: 모든 Origin() 허용
- **Connection URL**
    
    ```bash
    ws://localhost/websocket # local
    wss://coing.store/websocket # public
    ```
    

## WebSocket Message Send Endpoint (Client to Server)

### Chat

- **/app/chat/{market}**
- 특정 마켓(market 코드)에 대한 채팅 메시지를 서버로 전송
- ex) `/app/chat/BTC-KRW`

## WebSocket Message Send Endpoint (Server to Client)

### Chat

- **/sub/coin/chat/{market}**
- 해당 마켓에 대한 실시간 채팅 메시지를 수신
- ex) `/sub/coin/chat/BTC-KRW`

### Trade

- **/sub/coin/trade/{code}**
- 특정 코인의 실시간 체결 데이터 수신
- ex) `/sub/coin/trade/BTC-KRW`

### Orderbook

- **/sub/coin/orderbook/{code}**
- 특정 코인의 실시간 호가창 데이터 수신
- ex) `/sub/coin/orderbook/BTC-KRW`

### Ticker

- **/sub/coin/ticker/{code}**
- 특정 코인의 실시간 시세 정보 수신
- ex) `/sub/coin/ticker/BTC-KRW`