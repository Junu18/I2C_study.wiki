<html>
<body>
<!--StartFragment-->
<html><head></head><body>

<h1>I2C 물리적 설계 (B 파트) 학습 정리</h1>

<h2>학습 개요</h2>
<p>SPI를 배운 후 I2C의 물리적 설계를 이해하기 위해, 왜 Open-drain과 Pull-up 저항이 필요한지 체계적으로 학습함. 이후 슬레이브 내부에서 주소가 어떻게 해석되고 동작하는지도 논리적으로 분석함.</p>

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

<h3>Open-drain 구조</h3>
<pre><code>(아무것도 없음) ← 위쪽이 비어있음 (Open)
 |
─┴─ Output (Drain이 밖으로 나옴)
 |
[NMOS] ← 아래쪽 스위치만 있음
 |
GND
</code></pre>

<ul>
<li>LOW만 능동적으로 만들 수 있음</li>
<li>HIGH는 만들 수 없음 → 다음 단계에서 해결</li>
<li>여러 디바이스가 같은 선 공유해도 Short circuit 불가능</li>
</ul>

<hr>
<h2>4. 해결책 2단계: Pull-up 저항</h2>

<h3>문제: HIGH 상태를 어떻게 만들까?</h3>
<ul>
<li>NMOS OFF일 때는 SDA가 전기적으로 연결된 곳이 없음 → 부유 상태</li>
<li>Pull-up 저항을 통해 SDA를 VDD로 약하게 끌어올림</li>
</ul>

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

<p><strong>결과</strong>:</p>
<ul>
<li>누구도 SDA를 당기지 않으면 → Pull-up 저항 덕분에 HIGH 유지</li>
<li>누군가 LOW로 당기면 → 저항을 통해 전류 제한 → Short 없음</li>
</ul>

<hr>
<h2>5. SDA 제어 방식과 ACK 전송</h2>

<ul>
<li><strong>SCL = LOW</strong> → SDA는 변경 가능 (다음 비트 준비)</li>
<li><strong>SCL = HIGH</strong> → SDA는 샘플링됨 (현재 비트 유효)</li>
</ul>

<p>→ 이 원리를 이용해 슬레이브가 9번째 클럭에서 SDA를 LOW로 당기면 <strong>ACK 신호</strong>가 됨</p>

<hr>
<h2>6. 주소 기반 데이터 전송 구조</h2>

<h3>마스터 → 슬레이브 기본 전송 흐름</h3>
<ol>
<li>Start</li>
<li>슬레이브 주소 (7bit) + R/W 비트 (1bit)</li>
<li>ACK</li>
<li>워드 주소 (슬레이브 내부 주소)</li>
<li>ACK</li>
<li>데이터 (1바이트 이상)</li>
<li>ACKs</li>
<li>Stop</li>
</ol>

<p>📌 이때 워드 주소는 EEPROM, 센서 등에서 <strong>내부 레지스터나 메모리의 offset</strong>으로 사용됨</p>

<hr>
<h2>7. 슬레이브 내부 구조 – 주소 처리 로직</h2>

<h3>슬레이브 주소 vs. 워드 주소 구분</h3>
<ul>
  <li><strong>슬레이브 주소 (7비트)</strong>: I2C 버스 상에서 해당 슬레이브를 선택하기 위한 고유 주소</li>
  <li><strong>워드 주소 (n비트)</strong>: 슬레이브 내부에서 데이터를 저장하거나 읽을 위치 (offset)</li>
</ul>

<h3>슬레이브 내부 동작 (예: EEPROM)</h3>
<pre><code>// SystemVerilog 개념 예시
logic [6:0] my_addr = 7'b1101000;
logic [7:0] mem [0:255];       // 슬레이브 내부 메모리 공간
logic [7:0] addr_pointer;      // 마스터가 보낸 워드 주소 저장
</code></pre>

<ul>
<li>슬레이브 주소 일치 시 → ACK</li>
<li>다음 바이트는 워드 주소 → addr_pointer에 저장</li>
<li>그 다음 바이트는 실제 데이터 → mem[addr_pointer]에 write 또는 read</li>
</ul>

<h3>슬레이브에 ROM이 꼭 있어야 하나?</h3>
<ul>
<li><strong>아님!</strong> RAM, 레지스터, ROM 모두 가능</li>
<li>EEPROM처럼 비휘발성 저장소인 경우엔 ROM/Flash 기반</li>
</ul>

<h3>CPU 메모리 구조와 비교</h3>
<table border="1" cellpadding="5">
<tr><th>CPU</th><th>I2C 슬레이브</th></tr>
<tr><td>주소 버스로 메모리 접근</td><td>마스터가 바이트 단위로 주소 전송</td></tr>
<tr><td>메모리 맵 구조</td><td>내부 워드 주소를 기반으로 동작</td></tr>
<tr><td>Read/Write 신호로 동작 결정</td><td>R/W 비트 (1비트)로 결정</td></tr>
</table>

<h3>요약</h3>
<ul>
<li>슬레이브는 슬레이브 주소로 선택되고</li>
<li>워드 주소로 내부 메모리/레지스터의 위치를 결정함</li>
<li>이 구조는 CPU의 주소-데이터 처리 모델과 유사함</li>
</ul>

<hr>
<h2>학습 성과</h2>
<p>
✅ Short circuit이 왜 문제인지 이해<br>
✅ Open-drain이 왜 필요한지 이해<br>
✅ Pull-up 저항의 역할 이해<br>
✅ Floating과 IR drop 개념 이해<br>
✅ NMOS 기본 동작 이해<br>
✅ I2C의 물리적 설계 철학 이해<br>
✅ 슬레이브 주소와 워드 주소의 차이 이해<br>
✅ 슬레이브 내부 동작 구조 모델링 가능
</p>

<hr>
<h2>다음 단계</h2>
<p><strong>A. 실제 동작 시퀀스</strong></p>
<ul>
<li>Write 동작 상세</li>
<li>Read 동작 상세</li>
<li>타이밍 다이어그램 분석</li>
<li>FSM 기반 설계 방법</li>
</ul>

<p><strong>B. 이후 발전 방향</strong></p>
<ul>
<li>CMOS 동작 구조</li>
<li>BJT (NPN/PNP)</li>
<li>Verilog/SystemVerilog로 슬레이브 구현</li>
<li>Testbench로 I2C 통신 검증</li>
</ul>

</body></html>
<!--EndFragment-->
</body>
</html>
