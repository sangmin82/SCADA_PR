# Datacenter Power Supply Grid Scada Prerequisties
Datacenter 3phase Power Grid scada practice (CIMON)

<aside>
🌐 Software Prerequisites

- Modbus Slave
    - Modbus simulation and programming
    - Role : Field Device Simulation (Power Meters, UPS, Circuit Breakers, etc.)
    - Manual : [https://www.modbustools.com/mbslave-user-manual.html](https://www.modbustools.com/mbslave-user-manual.html)
    - Download : [https://www.modbustools.com/download.html](https://www.modbustools.com/download.html)
    
    <img width="462" height="375" alt="화면_캡처_2026-07-02_112255" src="https://github.com/user-attachments/assets/b6355820-75cc-4342-8d6a-9f81590a3611" />

- CIMON-D
    - Scada graphic Design tool
    - Role : Edit Scada graphics, Tad DBs and Scripts.
    - Manual : [https://www.cimon.co.kr/사용자매뉴얼-cimon-scada-사용자-매뉴얼-한글/](https://www.cimon.co.kr/%EC%82%AC%EC%9A%A9%EC%9E%90%EB%A7%A4%EB%89%B4%EC%96%BC-cimon-scada-%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%A7%A4%EB%89%B4%EC%96%BC-%ED%95%9C%EA%B8%80/)
    - Download : [https://www.cimon.co.kr/cimontouchv39110eng/?k=&c=&kind=&pageds=1#sb_pg](https://www.cimon.co.kr/cimontouchv39110eng/?k=&c=&kind=&pageds=1#sb_pg)
    
    <img width="780" height="648" alt="화면_캡처_2026-07-03_104902" src="https://github.com/user-attachments/assets/66663fcd-bcb8-4ea1-8fbe-cf73e16e0987" />

- CIMON-X
    - Scada Simulating tool
    - Role : Scada program Runtime tool
    - Manual : ://www.cimon.co.kr/설명서-기본기능제4장-cimonx/
    - Download : [https://www.cimon.co.kr/cimontouchv39110eng/?k=&c=&kind=&pageds=1#sb_pg](https://www.cimon.co.kr/cimontouchv39110eng/?k=&c=&kind=&pageds=1#sb_pg)
    
    <img width="781" height="647" alt="화면_캡처_2026-07-03_105305" src="https://github.com/user-attachments/assets/2092d197-8630-44b1-ab67-a8224c73985f" />

</aside>

<aside>
📁 Modbus Slave Prog. Set-Up

- Open Modbus Slave File
    - Path : SCADA_Practice\DATACENTER_Component_Slave
    - Open ‘Datacenter_power. MSW’ File
    
    <img width="662" height="183" alt="화면_캡처_2026-07-03_111110" src="https://github.com/user-attachments/assets/19f5c65c-7770-4454-ae9e-3b409725f399" />
    
- Connection
    - Modbu Slave Execute → Connection → Connect
    
    <img width="432" height="295" alt="스크린샷_2026-07-03_105806" src="https://github.com/user-attachments/assets/5d4ea282-d451-4f6c-95f5-1a42bf2e5796" />
    
    - Connection : Modbus TCP/IP
    - IP Address : Any Address, IPv4
        - Port : 502
    
    <img width="387" height="372" alt="S" src="https://github.com/user-attachments/assets/7ff7cdb0-a131-4bee-a6bc-29a9dc65157d" />

</aside>

<aside>
📁 CIMON Scada Set-Up

- Opem Scada Runtime File
    - Path : SCADA_Practice\DATACENTER_Grid_Scada
    - Open ‘DATACENTER_POWERSUPPLY.dbx’ File
    
    <img width="378" height="200" alt="화면_캡처_2026-07-03_112138" src="https://github.com/user-attachments/assets/f98d9cdb-bb93-4528-9f3c-1c83117ad355" />

- Connection
    - 파일 → 프로젝트 열기 → DATACENTER_POWERSUPPLY.prj
    
    <img width="740" height="477" alt="화면_캡처_2026-07-03_132205" src="https://github.com/user-attachments/assets/d5743e13-bff2-4e00-a1fd-f94977b7847c" />

    - 도구 → CimonX 실행
    
    <img width="637" height="447" alt="스크린샷_2026-07-03_132457" src="https://github.com/user-attachments/assets/d356f342-a8d0-4461-ae7a-093595d87c76" />

    - CimonX 실행
    
    <img width="1415" height="922" alt="화면_캡처_2026-07-03_132752" src="https://github.com/user-attachments/assets/cde29647-bedd-4997-bca7-d2f046aa99d7" />

</aside>

<aside>
▶️ Cimon-X Simulation

- Notes.
    
    
    1. Soft Oveload Condition (Warning)
    
    <img width="483" height="72" alt="화면_캡처_2026-07-06_105305" src="https://github.com/user-attachments/assets/97df1202-1d28-4713-80f3-c5dda08d3d66" />

    2. Downtime or Critical Fault 
    
    <img width="67" height="91" alt="화면_캡처_2026-07-06_105418" src="https://github.com/user-attachments/assets/7be63bdc-3c08-4925-9ac9-3afcf31c4cea" />

    3. Switch or Breaker Open 
    
    <img width="185" height="125" alt="화면_캡처_2026-07-06_110040" src="https://github.com/user-attachments/assets/690a3bb8-d52e-4f3c-a610-c453aa860029" />

    4. Switch or Breaker Close
    
    <img width="185" height="125" alt="화면_캡처_2026-07-06_110040 1" src="https://github.com/user-attachments/assets/39877497-a4dd-4282-b198-b928c8eeef7e" />

- Database info.
    - 보기 → 데이터베이스
    
    <img width="526" height="247" alt="스크린샷_2026-07-06_110807" src="https://github.com/user-attachments/assets/cf2c4e38-3378-40e0-90a2-a2cbea313852" />

    - How to read Tag info.
        - ***_V = Voltage [V]
        - ***_I = Current [A]
        - ***_PF = Powerfactor [%]
        - ***_LF = Loadfactor [%]
        - SW_**_** = Switch_Status
            - 1 = switch close, 0 = switch open
        
        <img width="485" height="427" alt="화면_캡처_2026-07-06_110532" src="https://github.com/user-attachments/assets/0c31b3bc-f9fd-4f27-b705-7cc6f74d2367" />

        <img width="373" height="220" alt="화면_캡처_2026-07-06_111511" src="https://github.com/user-attachments/assets/aa3f5853-ffee-4985-a108-a9af81e0cbbf" />

- How to Simulate
    - Click the 'Status' button corresponding to the desired situation in CIMONX
    
    <img width="1480" height="960" alt="화면_캡처_2026-07-06_103357" src="https://github.com/user-attachments/assets/b4203d41-2416-4424-b61c-95efa76641d3" />

    - Display of the load/equipment status table and power grid diagram matching the status.
    
    <img width="1808" height="893" alt="화면_캡처_2026-07-06_111937" src="https://github.com/user-attachments/assets/18b8900f-c583-48f8-a7e9-eaf24a92bab6" />

</aside>

<aside>
📌 Result

- Rated Power
    1. EMG1, EMG2, EMG3
    - Power = 76 kW
    - Voltage = 380 V
    - PF = 80 %
    - f = 60 Hz
    1. MP1, MP2
    - Voltage = 380 V
    - PF = 95 %
    - f = 60Hz
    1. UPS1, UPS2, UPS3, UPS4
    - Power = 288 kW
    - Voltage = 380 V
    - PF = 99 %
    - f = 60 Hz
    1. MCH_LOAD
    - Power = 228 kW
    - Voltage = 380 V
    - PF = 70 %
    - f = 60 Hz
    1. IT_LOAD
    - Power = 228 kW
    - Voltage = 380 V
    - PF = 99 %
    - f = 60 Hz
    1. A1, A2, A3 Switches (Breaker)
    - Power = 98 kW
    - Voltage = 380 V
    1. B1, B2 Switches (Breaker)
    - Power = 190 kW
    - Voltage = 380 V
    1. C1, C2  Switches (Breaker)
    - Power = 570 kW
    - Voltage = 380 V
    1. D1, D2, D3, D4 Switches (Breaker)
    - Power = 285 kW
    - Voltage = 380 V
- Status
    1. **Normal_OP**
        - A state where all UPS units, switches, and utility power sources are normal, with the load also operating stably at approximately 50% Load Factor.
        
        <img width="1912" height="901" alt="nom_Op" src="https://github.com/user-attachments/assets/c43a65ce-2c04-487e-9b44-d8ee67804744" />

    2. **MP1_Fault**
    - A contingency state where the entire system load has transferred to the redundant utility power source MP2 following a failure in MP1, operating under a single utility feeder condition.
        
        <img width="1906" height="892" alt="MP1_F" src="https://github.com/user-attachments/assets/9d902507-14d6-40bd-8e4d-0c2859393b56" />
        
    3. **MP1,2_Fault**
    - A total utility blackout state where both primary sources (MP1, MP2) have failed, triggering the Automatic Mains Failure (AMF) system to start the emergency generators (EMG) and sustain the entire system load.
        
        <img width="1915" height="896" alt="MP12F" src="https://github.com/user-attachments/assets/92249680-f9f4-4ade-9ebb-a2fbd94e7713" />
        
    4. **MP, EMG2_Fault**
    - Emergency N-Capacity Operation: Loss of generator redundancy (N+1 to N) due to a subsequent generator failure during a total utility blackout, operating under zero-fault-tolerance conditions.
        
        <img width="1913" height="890" alt="화면_캡처_2026-07-08_110024" src="https://github.com/user-attachments/assets/b0121180-2a1e-46b5-863e-96a3594b76b9" />
        
    5. **MP1_Fault, Buc_C_Tie_Breaker_Stuck**
    - Split-Bus Emergency Operation due to Tie-Breaker Failure: The MP2 utility power sustains its local loads, while the isolated MP1 side is powered independently by emergency generators (EMG) due to a bus tie-breaker malfunction.
        
        <img width="1903" height="892" alt="화면_캡처_2026-07-08_110024 1" src="https://github.com/user-attachments/assets/06621a9c-c464-4d69-bbf2-3a2c4bd9b948" />
        
    6. **MCH,IT_OVERLOAD, UPS1, UPS3_Fault**
    - Redundancy-Lost Critical Capacity Operation: A high-risk state where UPS redundancy is compromised due to UPS1 and UPS3 faults, forcing the remaining units (UPS2, UPS4) to operate at their near-maximum capacity (98% LF) to sustain the overloaded system.
        
        <img width="1908" height="892" alt="화면_캡처_2026-07-08_110024 2" src="https://github.com/user-attachments/assets/c2f06288-7b41-4890-bee6-2cb7e5a7dd56" />
        
    7. **MCH,IT_OVERLOAD, D1_SWITCH_Fault, UPS4_Fault, MP2_Fault**
    - Multi-Fault Critical Bypass Operation: Utility MP2 and the bus tie-breaker have failed, isolating the MP2 sector to be powered equally by three emergency generators. Due to a D1 switch failure and a 133% overload, MCH_LOAD has forced UPS4 into static bypass mode, drawing power directly from the generators. Meanwhile, the 125% overloaded IT_LOAD is stably distributed 50/50 between UPS2 (via MP1) and UPS3 (via emergency generators).
        
        <img width="1903" height="892" alt="화면_캡처_2026-07-08_110024 3" src="https://github.com/user-attachments/assets/49dcef3a-52e0-46b0-b14d-38145d308230" />
        
</aside>
