I2C 물리적 설계 파트

pull-up 저항에 대해서 공부해봤다

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>I2C 물리적 설계 (B 파트) 학습 정리</h1>
<h2>학습 개요</h2>
<p>SPI를 배운 후 I2C의 물리적 설계를 이해하기 위해, 왜 Open-drain과 Pull-up 저항이 필요한지 체계적으로 학습함.</p>
<hr>
<h2>1. 시작: SPI와 I2C의 물리적 차이</h2>
<h3>SPI의 신호 구조</h3>
<ul>
<li><strong>신호선</strong>: MOSI, MISO, SCLK, CS (최소 4개)</li>
<li><strong>특징</strong>: 각 선마다 한 디바이스만 능동적으로 제어
<ul>
<li>MOSI: Master만 drive</li>
<li>MISO: Slave만 drive</li>
<li>→ Conflict 불가능</li>
</ul>
</li>
</ul>
<h3>I2C의 신호 구조</h3>
<ul>
<li><strong>신호선</strong>: SDA, SCL (딱 2개)</li>
<li><strong>문제점</strong>: SDA 하나를 Master와 Slave가 <strong>번갈아가며</strong> 사용
<ul>
<li>Master가 데이터 전송: Master가 SDA 제어</li>
<li>Slave가 ACK 전송: Slave가 SDA 제어</li>
<li>→ <strong>Conflict 가능!</strong></li>
</ul>
</li>
</ul>
<hr>
<h2>2. 핵심 문제: Short Circuit</h2>
<h3>"능동적으로 전압을 결정한다"의 의미</h3>
<p>디지털 출력에서 신호를 만드는 방법:</p>
<ul>
<li><strong>HIGH (1) 만들기</strong>: 출력을 VDD(3.3V)에 연결</li>
<li><strong>LOW (0) 만들기</strong>: 출력을 GND(0V)에 연결</li>
</ul>
<h3>Short Circuit 발생 시나리오</h3>
<p><strong>상황</strong>: Master와 Slave가 동시에 SDA를 제어</p>
<ul>
<li>Master: SDA를 HIGH로 만들려고 → VDD에 연결</li>
<li>Slave: SDA를 LOW로 만들려고 → GND에 연결</li>
</ul>
<p><strong>결과</strong>:</p>
<pre><code>VDD (3.3V) ─┬─ SDA ─┬─ GND (0V)
         Master   Slave
</code></pre>
<ul>
<li>VDD와 GND가 직접 연결 (저항 거의 없음)</li>
<li><strong>엄청난 전류 발생</strong> → 칩 손상</li>
<li>이것이 <strong>Short circuit (단락)</strong></li>
</ul>
<hr>
<h2>3. 해결책 1단계: Open-drain 구조</h2>
<h3>일반적인 Push-pull 구조</h3>
<pre><code>VDD
 |
[PMOS] ← 위쪽 스위치 (HIGH 만들기)
 |
─┴─ Output
 |
[NMOS] ← 아래쪽 스위치 (LOW 만들기)
 |
GND
</code></pre>
<p><strong>특징</strong>:</p>
<ul>
<li>HIGH와 LOW 둘 다 <strong>능동적</strong>으로 만들 수 있음</li>
<li>하지만 여러 디바이스가 같은 선 공유 → Short circuit 위험</li>
</ul>
<h3>Open-drain 구조</h3>
<pre><code>(아무것도 없음) ← 위쪽이 비어있음 (Open)
 |
─┴─ Output (Drain이 밖으로 나옴)
 |
[NMOS] ← 아래쪽 스위치만 있음
 |
GND
</code></pre>
<p><strong>특징</strong>:</p>
<ul>
<li><strong>LOW만 능동적으로 만들 수 있음</strong> (NMOS ON → GND 연결)</li>
<li>HIGH는 만들 수 없음</li>
<li>여러 디바이스가 같은 선 공유해도 <strong>Short circuit 불가능</strong>
<ul>
<li>모두 LOW 만들 때: 전부 GND 연결 → 문제없음</li>
<li>아무도 당기지 않을 때: ??? (다음 단계에서 해결)</li>
</ul>
</li>
</ul>
<h3>"Open-drain"이라는 이름의 의미</h3>
<p><strong>NMOS 트랜지스터의 3개 단자</strong>:</p>
<ul>
<li><strong>Gate (G)</strong>: 스위치 제어 신호</li>
<li><strong>Source (S)</strong>: 한쪽 끝 (보통 GND 연결)</li>
<li><strong>Drain (D)</strong>: 다른 쪽 끝 (출력)</li>
</ul>
<p><strong>Open-drain</strong> = Drain 위쪽이 비어있다 (아무것도 연결 안 됨)</p>
<hr>
<h2>4. 해결책 2단계: Pull-up 저항</h2>
<h3>문제: HIGH 상태를 어떻게 만들까?</h3>
<p>Open-drain 구조에서:</p>
<ul>
<li>NMOS ON (Gate=1) → Output = LOW ✅ (정의됨)</li>
<li>NMOS OFF (Gate=0) → Output = ??? ❌ (정의 안 됨)</li>
</ul>
<p><strong>Floating 상태</strong>:</p>
<ul>
<li>출력이 VDD에도, GND에도 연결 안 됨</li>
<li>전압이 불안정하게 왔다갔다</li>
<li>주변 노이즈에 취약</li>
<li>→ 회로가 제대로 동작 안 함</li>
</ul>
<h3>Pull-up 저항 추가</h3>
<pre><code>VDD (3.3V)
 |
 R (Pull-up 저항, 보통 4.7kΩ)
 |
─┼─ SDA
 |
[NMOS]
 |
GND
</code></pre>
<hr>
<h2>5. Pull-up 저항 동작 원리</h2>
<h3>상황 1: NMOS OFF (스위치 열림)</h3>
<pre><code>VDD (3.3V)
 |
 R
 |
─┼─ SDA ← 전류가 흐를 수 있나?
 |
[NMOS: OFF] ← 끊김!
 |
GND
</code></pre>
<p><strong>분석</strong>:</p>
<ul>
<li>스위치가 끊겨서 전류가 흐를 수 없음</li>
<li>SDA는 저항을 통해 VDD와 연결된 상태</li>
<li><strong>SDA = 3.3V (HIGH)</strong> ✅</li>
</ul>
<h3>상황 2: NMOS ON (스위치 닫힘)</h3>
<pre><code>VDD (3.3V)
 |
 R (4.7kΩ)
 |
─┼─ SDA
 |
[NMOS: ON, 저항≈0Ω]
 |
GND (0V)
</code></pre>
<p><strong>분석</strong>:</p>
<ul>
<li>전류가 VDD → 저항 → SDA → NMOS → GND 경로로 흐름</li>
<li>저항이 전류를 제한 → <strong>안전한 전류</strong> (Short가 아님!)</li>
</ul>
<p><strong>IR drop 계산</strong>:</p>
<ul>
<li>Pull-up 저항의 전압 강하: V = I × 4.7kΩ ≈ 3.3V</li>
<li>NMOS의 전압 강하: V = I × 0Ω ≈ 0V</li>
<li><strong>SDA = VDD - 3.3V = 0V (LOW)</strong> ✅</li>
</ul>
<p>또는:</p>
<ul>
<li><strong>SDA = GND + 0V = 0V (LOW)</strong> ✅</li>
</ul>
<hr>
<h2>6. 중요 개념 정리</h2>
<h3>IR drop (전압 강하)</h3>
<p><strong>정의</strong>: 전류가 저항을 지나갈 때 전압이 떨어지는 현상</p>
<ul>
<li><strong>V = I × R</strong> (옴의 법칙)</li>
<li>저항이 클수록 전압 강하가 큼</li>
<li>저항이 작을수록 전압 강하가 작음</li>
</ul>
<p><strong>예시</strong>:</p>
<pre><code>3.3V ← 저항 위쪽
 |
[R] ← IR drop 발생
 |
?V  ← 저항 아래쪽
</code></pre>
<p>만약 IR drop = 3.3V라면:</p>
<ul>
<li>아래쪽 = 3.3V - 3.3V = 0V</li>
</ul>
<p><strong>중요</strong>: 전압은 다시 올라가지 않음!</p>
<h3>Floating (부유 상태)</h3>
<p><strong>정의</strong>: 신호선이 VDD에도 GND에도 연결되지 않은 상태</p>
<ul>
<li>전압이 불확실하고 불안정</li>
<li>노이즈에 취약</li>
<li>회로 오동작 원인</li>
</ul>
<h3>"강하게 연결"의 의미</h3>
<p>NMOS ON일 때 SDA가 GND에 "강하게 연결"된다:</p>
<ul>
<li>NMOS 저항 ≈ 0Ω</li>
<li>SDA와 GND 사이 전압 차이 ≈ 0V</li>
<li>즉, SDA ≈ GND = 0V</li>
</ul>
<hr>
<h2>7. NMOS와 PMOS 기초</h2>
<h3>NMOS (N-type MOSFET)</h3>
<p><strong>구조</strong>:</p>
<pre><code>   D (Drain)
   |
G ─┤ (Gate)
   |
   S (Source)
</code></pre>
<p><strong>동작</strong>:</p>
<ul>
<li><strong>Gate = 0 (0V)</strong> → OFF (D와 S 사이 끊김)</li>
<li><strong>Gate = 1 (3.3V)</strong> → ON (D와 S 사이 연결됨)</li>
</ul>
<p><strong>역할</strong>: 전기로 제어하는 스위치</p>
<h3>PMOS (P-type MOSFET)</h3>
<p><strong>동작</strong> (NMOS와 <strong>반대</strong>):</p>
<ul>
<li><strong>Gate = 0</strong> → ON</li>
<li><strong>Gate = 1</strong> → OFF</li>
</ul>
<h3>Push-pull 구조 (CMOS)</h3>
<pre><code>VDD
 |
[PMOS] ← G=0이면 ON, G=1이면 OFF
 |
─┴─ Output
 |
[NMOS] ← G=0이면 OFF, G=1이면 ON
 |
GND
</code></pre>
<p><strong>HIGH 만들기</strong> (Gate = 0):</p>
<ul>
<li>PMOS ON, NMOS OFF → Output = VDD</li>
</ul>
<p><strong>LOW 만들기</strong> (Gate = 1):</p>
<ul>
<li>PMOS OFF, NMOS ON → Output = GND</li>
</ul>
<hr>
<h2>8. 최종 정리: Open-drain + Pull-up</h2>
<h3>완전한 회로</h3>
<pre><code>VDD (3.3V)
 |
 R (Pull-up)
 |
─┼─ SDA (I2C 버스)
 |
 ├── [NMOS] Master
 |     |
 |    GND
 |
 └── [NMOS] Slave
       |
      GND
</code></pre>
<h3>동작 요약</h3>

상황 | Pull-up 저항 | NMOS | SDA 전압 | SDA 상태
-- | -- | -- | -- | --
아무도 안 당김 | 전류 안 흐름 | OFF | 3.3V | HIGH ✅
누군가 당김 | 전류 흐름 (제한됨) | ON | 0V | LOW ✅


<hr>
<h2>학습 성과</h2>
<p>✅ Short circuit이 왜 문제인지 이해<br>
✅ Open-drain이 왜 필요한지 이해<br>
✅ Pull-up 저항의 역할 이해<br>
✅ Floating과 IR drop 개념 이해<br>
✅ NMOS 기본 동작 이해<br>
✅ I2C의 물리적 설계 철학 이해</p>
<hr>
<h2>다음 단계</h2>
<p><strong>A. 실제 동작 시퀀스</strong></p>
<ul>
<li>Write 동작 상세</li>
<li>Read 동작 상세</li>
<li>타이밍 다이어그램</li>
</ul>
<p><strong>나중에 깊게 배울 내용</strong></p>
<ul>
<li>PMOS/CMOS 상세</li>
<li>BJT (NPN/PNP)</li>
<li>트랜지스터 물리학</li>
</ul></body></html><!--EndFragment-->
</body>
</html>