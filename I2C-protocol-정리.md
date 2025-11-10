I2C 통신 프로토콜 학습 정리
1. SPI vs I2C: 기본 비교
신호선 개수

SPI: 4개 (MOSI, MISO, SCLK, CS)

데이터선 2개 (양방향 동시 가능)
클럭 1개
Slave 선택 1개 이상


I2C: 2개

SDA (Serial Data) - 데이터선 1개
SCL (Serial Clock) - 클럭선 1개



통신 방식

SPI: Full-duplex (MOSI/MISO 동시 양방향)
I2C: Half-duplex (SDA 하나를 시간 나눠서 사용)

Slave 선택 방식

SPI: CS(Chip Select) 신호로 하드웨어적 선택
I2C: 7-bit 주소로 소프트웨어적 선택 (Memory mapped I/O와 유사한 개념)


2. I2C 통신 프로토콜 순서
기본 시퀀스

START condition - 통신 시작 신호
Slave 주소 + R/W bit (총 8-bit)

7-bit: Slave 주소
1-bit: Read(1) 또는 Write(0)


ACK/NACK - Slave의 응답
Data 전송 - 실제 데이터 byte 전송
ACK/NACK - 매 byte마다 확인
STOP condition - 통신 종료 신호

Serial 통신의 특징

물리적 전송: 1-bit씩 순차적으로 전송 (serial)
논리적 처리: 8-bit (1 byte) 단위로 묶어서 처리
첫 번째 byte: 7-bit 주소 + 1-bit R/W (제어 정보)
이후 byte들: 8-bit 순수 데이터


3. ACK/NACK의 역할
SPI의 done 신호와 비교

SPI: slave_done 신호로 전송 완료 확인
I2C: ACK/NACK로 매 byte마다 수신 확인

ACK 타이밍

매 byte마다 발생 (주소 byte뿐만 아니라 모든 데이터 byte 후)
총 9 클럭 사이클: 8-bit 데이터 + 1-bit ACK
처음 8 클럭: Master가 SDA 제어
9번째 클럭: Slave가 SDA 제어

ACK (0): "잘 받았어"
NACK (1): "못 받았어" 또는 "더 이상 안 받을게"



Half-duplex의 핵심

SDA 제어권이 Master ↔ Slave 사이에서 전환됨


4. START/STOP Condition
SPI와의 차이

SPI: CS 신호의 edge로 시작/종료
I2C: CS 신호가 없음 → SDA/SCL의 특별한 타이밍 조합으로 구분

조건 (조합 논리가 아님!)

START: SCL=HIGH 상태에서 SDA가 falling edge (1→0)
STOP: SCL=HIGH 상태에서 SDA가 rising edge (0→1)

구현 방식

Edge detector 필요
일반 데이터 전송과 구분하기 위한 특별한 프로토콜

systemverilog// Edge detection 예시
logic sda_prev;
always_ff @(posedge clk) begin
    sda_prev <= sda;
end

wire sda_rising = sda && !sda_prev;   // 0→1
wire sda_falling = !sda && sda_prev;  // 1→0

assign start_condition = scl && sda_falling;
assign stop_condition = scl && sda_rising;

5. 물리적 설계: Short Circuit 문제
문제 상황

여러 디바이스가 SDA 하나를 공유
Master와 Slave가 동시에 제어 가능 → 충돌 위험

능동적으로 전압을 결정한다는 의미

HIGH 만들기: 출력을 VDD(3.3V)에 연결
LOW 만들기: 출력을 GND(0V)에 연결
일반 디지털 출력: 두 가지 모두 가능

Short Circuit이란?

Master가 SDA를 HIGH(VDD)로 → VDD 연결
동시에 Slave가 SDA를 LOW(GND)로 → GND 연결
결과: VDD ─ SDA ─ GND 직접 연결
문제: 엄청난 전류 발생 → 칩 손상


6. 해결책: Open-drain + Pull-up Resistor
역할 구분 (중요!)

Open-drain 설계 = Short circuit 방지

디바이스가 "LOW로만 당길 수 있음"
"HIGH로 밀어낼 수 없음"
→ 충돌 불가능


Pull-up resistor = Float 방지

아무도 선을 당기지 않을 때 (Hi-Z 상태)
선이 floating 되는 것 방지
디폴트로 HIGH 상태 유지



Floating이란?

선이 VDD에도, GND에도 연결 안 된 상태
전압이 불안정하게 왔다갔다
주변 노이즈에 취약
→ 회로가 제대로 동작 안 함