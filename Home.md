<hr>
<h2>9. I2C 슬레이브 내부 구조 – 주소 처리 로직 이해</h2>

<h3>슬레이브 주소 vs. 내부 메모리 주소</h3>
<ul>
  <li><strong>슬레이브 주소 (7비트)</strong>: I2C 버스 상에서 어떤 슬레이브 장치인지 식별하는 용도</li>
  <li><strong>워드 주소 (Word Address)</strong>: 슬레이브 내부에서 데이터 읽고 쓸 위치 (offset 개념)</li>
</ul>
<p>📌 둘을 혼동하지 않도록 주의!<br>
슬레이브 주소는 외부에서 장치를 구분하기 위한 "ID"이고,<br>
워드 주소는 장치 내부의 저장 공간을 지정하는 "offset"이다.</p>

<h3>통신 흐름에서의 주소 처리</h3>
<p>일반적인 Write 또는 Read 흐름에서 마스터는 다음 순서로 데이터를 보냄:</p>
<ol>
  <li><strong>슬레이브 주소 + R/W 비트</strong> (마스터 → 슬레이브)</li>
  <li><strong>워드 주소</strong> (데이터를 읽거나 쓸 위치)</li>
  <li><strong>데이터 바이트</strong></li>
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
  <li><strong>아니오!</strong> 반드시 ROM일 필요 없음</li>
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

<h3>중요 개념 요약</h3>
<ul>
  <li>I2C 슬레이브도 내부 주소 디코딩 로직이 존재</li>
  <li>슬레이브는 "슬레이브 주소"로 선택되고, "워드 주소"로 내부 위치를 정함</li>
  <li>마스터는 항상 워드 주소를 먼저 보내야 슬레이브가 어디를 읽고 쓸지 알 수 있음</li>
</ul>
