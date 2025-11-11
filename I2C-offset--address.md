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
