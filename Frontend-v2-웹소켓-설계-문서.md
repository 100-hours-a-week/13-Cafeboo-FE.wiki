# CafeBoo 프론트엔드 웹소켓 설계 문서
[노션 페이지 상세 설명](https://quill-unicorn-b73.notion.site/CafeBoo-2011411c5f5580d6b0eedcac0448a815?pvs=4)

<br>

## **프로젝트 목표 및 구현 범위 (v2 기준)**

v2 기간에는 ‘커피챗’ 메뉴를 구현한다. 

### ✅ 목표

- 실시간 그룹 채팅 서비스 구현
- 채팅방 생성 및 입장 기능 지원
- 채팅방 내 메시지 실시간 송수신 구현
- 채팅방 목록 및 각 채팅방의 현재 인원 수 실시간 반영
- 안정적인 WebSocket 연결 및 자동 재연결 지원

### ✅ 구현 기능 목록

| 기능 | 설명 |
| --- | --- |
| 채팅방 목록 조회 | 서버에서 전체 채팅방 목록을 구독 및 렌더링 |
| 채팅방 생성 | 새로운 채팅방 생성 시 목록 자동 업데이트 |
| 채팅방 입장/퇴장 | 입장 시 메시지 구독, 퇴장 시 구독 해제 및 인원 감소 처리 |
| 메시지 송신 | 사용자가 입력한 메시지를 서버에 전송 |
| 메시지 수신 | 해당 채팅방에 publish된 메시지를 구독하여 실시간 표시 |
| 인원 수 표시 | 채팅방 내 접속 인원 수 실시간 갱신 |
| 연결 상태 표시 | WebSocket 연결 상태에 따라 UI 상태 표시 (연결됨, 끊김, 재시도 등) |
| 인증 연동 | 로그인된 사용자 기반으로만 메시지 송수신 허용 (JWT 토큰 등 활용 가능) |



<br>

## 기술 스택 개요



- **SockJS**: 다양한 환경에서 안정적인 WebSocket 연결을 보장하는 fallback 지원 라이브러리
- **Stomp**: STOMP 프로토콜 기반 메시지 브로커 클라이언트. Pub/Sub 방식으로 채팅 메시지를 구조화


<br>

## 선택 기술에 대한 근거



### ✅ 메시징 프로토콜(Pub/Sub 모델)

- **Stomp**
    - 메시지를 주제 단위로 송수신할 수 있어 채팅방 단위의 pub/sub 구조를 쉽게 구현 가능
    - 메시지 형식이 명확히 정의되어 유지보수 및 확장에 유리
    - Spring 기반 백엔드와 호환성 우수
- **AMQP**
    - 복잡한 메시징 요구사항을 충족하는 상황에서 많이 사용되고, 신뢰성 높은 메시징 보장
    - 러닝 커브가 높아 디버깅하기 어려움.
    - RabbitMQ 같은 브로커를 직접 운영해야 하며, 설정 복잡함
- **MQTT**
    - 메시지 오버헤드가 작아 IoT 기기, 모바일 환경에 적합
    - 연결이 끊겨도 재연결 시 구독 상태와 메시지 유지 가능
- **STOMP는 WebSocket 기반의 경량 메시지 포맷으로 v2 목표에 맞게 실시간 채팅을 구현하기 위한 채팅 UI에 가장 적합하다고 판단**

### ✅ **실시간 메시징 전송 방식**

- **SockJS**
    - WebSocket을 기본 연결로 사용
    - 브라우저 또는 네트워크 정책에 따라 WebSocket 연결이 불가능한 경우 fallback 방식을 통해 연결을 유지할 수 있어서 서비스 안정성이 높음
- **Socket.IO**
    - 이벤트 기반으로 reconnect, fallback 내장
    - Node.js 환경에 최적화되어 있어 Spring와 연동 어려움
- **SockJS는 WebSocket + Stomp와의 연동이 원활하여 채팅 같은 실시간 서비스에서 안정성을 보장하는 선택**

<br>

## 초기 설치 및 설정 (pnpm 기준)

### ✅ 필수 패키지 설치

```
pnpm add sockjs-client @stomp/stompjs
```

### ✅ 타입 지원

```
pnpm add -D @types/sockjs-client
```

### ✅ 환경 설정

- `.env` 파일에 WebSocket 서버 주소 설정
- WebSocket 연결 URL: `${VITE_API_BASE_URL}/ws-stomp`
- 인증이 필요한 경우 Access Token을 `connectHeaders`에 포함하여 연결

<br>

## 채팅 기능 구현 및 통신 구조

### 1. WebSocket 연결 및 클라이언트 설정

```tsx
import SockJS from 'sockjs-client';
import { Client } from '@stomp/stompjs';

const client = new Client({
  webSocketFactory: () => new SockJS(import.meta.env.VITE_API_BASE_URL + '/ws-stomp'),
  connectHeaders: {
    Authorization: `Bearer ${localStorage.getItem('access_token')}`
  },
  reconnectDelay: 5000,
  heartbeatIncoming: 4000,
  heartbeatOutgoing: 4000,
  onConnect: () => {
    console.log('WebSocket connected');
  },
  onStompError: (frame) => {
    console.error('Broker error:', frame.headers['message']);
  }
});

client.activate();
```

### 2. 채팅방 구독 및 메시지 수신

```tsx
client.subscribe(`/sub/chat/room/${roomId}`, (message) => {
  const payload = JSON.parse(message.body);
  // 상태 또는 메시지 리스트 업데이트
});
```

### 3. 메시지 발행

```tsx
client.publish({
  destination: '/pub/chat/message',
  body: JSON.stringify({
    roomId,
    sender: myNickname,
    message: text,
    type: 'TALK'
  })
});
```

### 4. 채팅방 목록 실시간 수신

```tsx
client.subscribe('/sub/chat/rooms', (message) => {
  const roomList = JSON.parse(message.body);
  // 채팅방 목록 상태 갱신
});
```

### 5. 채팅방 유저 수 실시간 반영

```tsx
client.subscribe(`/sub/chat/room/${roomId}/users`, (message) => {
  const userCount = JSON.parse(message.body);
  // 사용자 수 상태 업데이트
});
```

### 6. 채팅방 리스트(탭 전환)

```tsx
useEffect(() => {
  if (!client.connected) return;

  // 이전 구독 해제
  previousSubscription?.unsubscribe();

  const newSub = client.subscribe(`/sub/chat/rooms/${tab}`, (message) => {
    const rooms = JSON.parse(message.body);
    setRooms(rooms);
  });

  setPreviousSubscription(newSub);

  return () => {
    newSub.unsubscribe(); 
  };
}, [tab]);
```

<br>

## 상태 관리 구조

- **Zustand**

```tsx
interface ChatState {
  rooms: ChatRoom[];
  messagesByRoom: Record<string, ChatMessage[]>;
  userCounts: Record<string, number>;
  connectionStatus: 'CONNECTED' | 'DISCONNECTED' | 'RECONNECTING';
}
//api 설계에 따라 변동 가능
```

- 메시지 수신 시 상태 내 `messagesByRoom[roomId]`에 메시지 push
- 새 방 생성 시 `rooms` 갱신, 인원 수 변경 시 `userCounts` 갱신