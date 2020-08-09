# Function Point: GSC

| General System Characteristic | Brief Description                                                                                                                 |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Data communications           | How many communication facilities are there to aid in the transfer or exchange of information with the application or system?     |
| Distributed data processing   | How are distributed data and processing functions handled?                                                                        |
| Performance                   | Did the user require response time or throughput?                                                                                 |
| Heavily used configuration    | How heavily used is the current hardware platform where the application will be executed?                                         |
| Transaction rate              | How frequently are transactions executed daily, weekly, monthly, etc.?                                                            |
| On-Line data entry            | What percentage of the information is entered On-Line?                                                                            |
| End-user efficiency           | Was the application designed for end-user efficiency?                                                                             |
| On-Line update                | How many ILF’s are updated by On-Line transaction?                                                                                |
| Complex processing            | Does the application have extensive logical or mathematical processing?                                                           |
| Reusability                   | Was the application developed to meet one or many users needs?                                                                    |
| Installation ease             | How difficult is conversion and installation?                                                                                     |
| Operational ease              | How effective and/or automated are start-up, back up, and recovery procedures?                                                    |
| Multiple sites                | Was the application specifically designed, developed, and supported to be installed at multiple sites for multiple organizations? |
| Facilitate change             | Was the application specifically designed, developed, and supported to facilitate change?                                         |

## Degree of Influence (DI)

- 0 Factor not present or no influence
- 1 Incidental influence
- 2 Moderate influence
- 3 Average influence
- 4 Significant influence
- 5 Strong influence throughout

## hailua.com.vn

| No  | CSC                        | DI (0-5) | Rationale                                                |
| --- | -------------------------- | -------- | -------------------------------------------------------- |
| 1   | Data Communications        | 5        | Web-based application that communicates with two systems |
| 2   | Distributed Processing     | 4        | Data is transferred to and from two external systems     |
| 3   | Performance                | 3        | Web-based application but no specific requirements       |
| 4   | Heavily Used Configuration | 0        | No restriction (e.g., using dedicated server)            |
| 5   | Transaction Rates          | 0        | No specific requirements, not anticipated                |
| 6   | Online Data Entry          | 5        | All transactions are interactive                         |
| 7   | End User Efficiency        | 4        | Web-based application, but no analysis is needed         |
| 8   | Online Update              | 3        | Web-based application                                    |
| 9   | Complex Processing         | 0        | Simple application with simple processing                |
| 10  | Reusability                | 0        | No reused code needed                                    |
| 11  | Installation Ease          | 1        | Set up is needed                                         |
| 12  | Operational Ease           | 3        | Backup and recovery are needed                           |
| 13  | Multiple Sites             | 2        | Multiple servers are needed, but they are identical      |
| 14  | Facilitate Change          | 0        | Not required                                             |
|     | Total                      | 30       |                                                          |