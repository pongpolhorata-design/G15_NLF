# G15 NLF — Smart Farm Network (AS65115)

Inter-Networking / CCNP EN Core Networking — Group 15 exam project (submitted 11 Oct 2026).

## Contents
| Path | Description |
|---|---|
| `configs/G15_All_Device_Configurations_2026-10-11.docx` | All device configurations (editable) |
| `configs/G15_All_Device_Configurations_2026-10-11.pdf` | All device configurations (PDF) |
| `evidence/G15_NLF_Exam_Editable_Selected_Evidence.pdf` | Exam document + test evidence (TC04–TC07, A01–A09) |

## Address summary
| Item | Value |
|---|---|
| ASN | 65115 |
| Organization | 10.15.0.0/16 |
| HQ LAN / Branch LAN | 10.15.0.0/20 / 10.15.16.0/20 |
| Loopbacks | 10.15.255.0/24 (/32) |
| HQ Public / Branch Public | 198.51.100.48/28 / 198.51.100.184/29 |
| HQ Primary / Backup WAN | 172.31.1.60/30 / 172.31.2.60/30 |
| Branch WAN | 172.31.11.60/30 |
| Tunnel T1 / T2 | 172.30.15.0/30 / 172.30.15.4/30 |

Stack: OSPFv2 (HQ), eBGP to ISP1/ISP2 with exact prefix filters, iBGP between HQ CEs, GRE T1/T2 to Branch, HSRP + LACP on MLS pair, zone ACLs, NTP/Syslog → Wazuh (DET-01/DET-02).

Public addresses are documentation ranges, for lab use only.

## Team — เสี่ยต้นสั่งลุย
นายปริณ ปริบุญณะ · นายกิจภานัทธ์ นามโยธา · นายพร้อมพงศ์ ศรีสวาสดิ์ · นายภูมิพัฒน์ วรรณชัย · นายฉันทวัฒน์ ชานนท์ · นายปองพล หอระตะ · นายพชร ทับมั่นนวพร
