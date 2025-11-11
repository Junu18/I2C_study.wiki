<hr>
<h2>9. I2C 슬레이브 내부 구조 – 주소 처리 로직 이해</h2>

<h3>슬레이브 주소 vs. 내부 메모리 주소</h3>
<ul>
  <li><strong>슬레이브 주소 (7비트)</strong>: I2C 버스 상에서 어떤 슬레이브 장치인지 식별하는 용도</li>
  <li><strong>워드 주소 (Word Address)</strong>: 슬레이브 내부에서 데이터 읽거나 쓸 위치 (offset 개념)</li>
</ul>
<p>📌 둘을 혼동하지 않도록 주의!<br>
슬레이브 주소는 외부에서 장치를 구분하기 위한 "ID"이고,<br>
워드 주소는 장치 내부의 저장 공간을 지정하는 "offset"이다.</p>

<h3>통신 흐름에서의 주소 처리</h3>
<p>일반적인 Write 또는 Read 흐름에서 마스터는 다음 순서로 데이터를 보냄:</p>
<ol>
  <li><strong>슬레이브 주소 + R/W 비트</strong> (마스터 → 슬레이브)</li>
  <li><strong>워드 주소</strong> (슬레이브 내부 데이터 위치 지정)</li>
  <li><strong>데이터 바이트</strong> (읽거나 쓸 값)</li>
</ol>

<h3>슬레이브 내부 로직 예시</h3>
<pre><code>// SystemVerilog 개념 예시
logic [6:0] my_addr = 7'b1101000;          // 슬레이브 주소
logic [7:0] mem [0:255];                   // 내부 메모리 (예: EEPROM 구조)
logic [7:0] addr_pointer;                  // 워드 주소 저장용
</code></pre>
<ul>
  <li>1단계: 슬레이브 주소가 일치하면 ACK</li>
  <li>2단계: 마스터가 보낸 워드 주소 저장 → addr_pointer</li>
  <li>3단계:
    <ul>
      <li>Write 모드 → mem[addr_pointer]에 저장</li>
      <li>Read 모드 → mem[addr_pointer]에서 데이터 읽어 SDA로 전송</li>
    </ul>
  </li>
</ul>

<h3>메모리 타입은 ROM이어야 하나?</h3>
<ul>
  <li><strong>아니오!</strong> 반드시 ROM일 필요는 없음</li>
  <li>RAM, 레지스터 파일 등 어떤 저장 방식이든 가능</li>
  <li>EEPROM처럼 영구 저장이 필요한 경우 ROM/Flash 형태 사용</li>
</ul>

<h3>CPU 주소 처리와의 비교</h3>
<table border="1" cellpadding="5">
<tr><th>CPU 설계</th><th>I2C 슬레이브</th></tr>
<tr><td>주소 버스를 통해 Memory Address 지정</td><td>마스터가 워드 주소를 바이트 단위로 전송</td></tr>
<tr><td>Memory Map에 따라 처리</td><td>슬레이브가 수신한 주소를 내부 포인터로 저장</td></tr>
<tr><td>Read/Write 제어 신호 분리</td><td>R/W 비트로 읽기/쓰기 결정</td></tr>
</table>

<h3>슬레이브 내부 저장소와 메모리 맵 설계</h3>
<p>I2C 슬레이브는 보통 내부에 하나의 저장 공간(RAM 또는 ROM)을 만들고, 그 안에서 외부 offset으로 오는 데이터와 슬레이브 내부 동작을 위한 레지스터를 함께 관리합니다.</p>

<p>📌 즉, 마스터는 단순히 주소(offset)를 보낼 뿐인데, 슬레이브는 그 주소가 어떤 역할인지 해석해서 대응합니다.</p>

<h4>예시: 슬레이브 내부 메모리 맵</h4>
<table border="1" cellpadding="5">
<tr><th>주소 (offset)</th><th>역할</th><th>설명</th></tr>
<tr><td>0x00</td><td>Device ID</td><td>읽기 전용, 슬레이브 식별용</td></tr>
<tr><td>0x01</td><td>Control Register</td><td>슬레이브 동작 제어용</td></tr>
<tr><td>0x02</td><td>Status Register</td><td>슬레이브 상태 확인</td></tr>
<tr><td>0x10 ~ 0x1F</td><td>Data Buffer</td><td>마스터와 주고받을 일반 데이터 공간</td></tr>
<tr><td>0x20 ~ 0xFF</td><td>Reserved</td><td>추후 기능 확장을 위해 예약</td></tr>
</table>

<h4>SystemVerilog 설계 관점</h4>
<pre><code>// 내부 저장소는 하나의 배열로 구성
logic [7:0] mem [0:255];          // ROM 또는 RAM

// 주소 포인터는 마스터가 워드 주소를 보낼 때 저장
logic [7:0] addr_pointer;

always_ff @(posedge clk) begin
  if (write_mode) begin
    mem[addr_pointer] <= sda_data_in;  // Write
  end else if (read_mode) begin
    sda_data_out <= mem[addr_pointer]; // Read
  end
end
</code></pre>

<h4>ROM 하나로 모든 기능을 처리할 수 있나요?</h4>
<ul>
  <li>✅ 가능함. ROM 하나만으로도 슬레이브 전체 기능을 구성할 수 있음</li>
  <li>📌 단, 쓰기 동작이 필요하다면 ROM 대신 RAM 또는 플래시 에뮬레이션 필요</li>
  <li>➡ 주소 기반으로 레지스터와 데이터 메모리를 모두 통합해서 관리</li>
</ul>

<h4>설계 장점</h4>
<ul>
  <li>슬레이브 내부 구조가 간결함</li>
  <li>주소 맵만 정의하면 기능 확장이 쉬움</li>
  <li>시뮬레이션과 디버깅 시 직관적인 접근 가능</li>
</ul>

<p>📌 결론: I2C 슬레이브 내부에 하나의 저장소(ROM/RAM)를 만들고, 그 안에서 모든 워드 주소와 제어 레지스터를 통합 관리하는 방식이 일반적이며 효율적인 구조입니다.</p>
