| RID   | Username          | NTLM Hash                        |
| ----- | ----------------- | -------------------------------- |
| 500   | Administrator     | af0686cc0ca8f04df42210c9ac980760 |
| 502   | krbtgt            | 4e9815869d2090ccfca61c1fe0d23986 |
| 1000  | DCORP-DC$         | 834ab687d4ebfd9f66af13ad9f069bd9 |
| 1103  | mcorp$            | b499446eaf92ddca0ce4e465f10b56fb |
| 1104  | US$               | 0fe68566292b9c7f5c5cdddb20c515d7 |
| 1105  | DCORP-ADMINSRV$   | b5f451985fd34d58d5120816d31b5565 |
| 1106  | DCORP-APPSRV$     | b4cb7bf8b93c78b8051c7906bb054dc5 |
| 1107  | DCORP-CI$         | af76d044b9f14ba069dfa07d1f4fa72c |
| 1108  | DCORP-MGMT$       | 0878da540f45b31b974f73312c18e754 |
| 1109  | DCORP-MSSQL$      | b205f1ca05bedace801893d6aa5aca27 |
| 1110  | DCORP-SQL1$       | 5173a52f85d90116fdff914f76c05bc0 |
| 1112  | ecorp$            | 8dcfee918b47ef114e831d49b53b7704 |
| 1113  | sqladmin          | 07e8be316e3da9a042a9cb681df19bf5 |
| 1114  | websvc            | cc098f204c5887eaa8253e7c2749156f |
| 1115  | srvadmin          | a98e18228819e8eec3dfa33cb68b0728 |
| 1117  | appadmin          | d549831a955fee51a43c83efb3928fa7 |
| 1118  | svcadmin          | b38ff50264b74508085d82c69794a4d8 |
| 1119  | testda            | a16452f790729fa34e8f3a08f234a82c |
| 1120  | mgmtadmin         | 95e2cd7ff77379e34c6e46265e75d754 |
| 1121  | ciadmin           | e08253add90dccf1a208523d02998c3d |
| 1122  | sql1admin         | e999ae4bd06932620a1e78d2112138c6 |
| 4181  | studentadmin      | d1254f303421d3cdbdc4c73a5bce0201 |
| 17101 | devopsadmin       | 63abbf0737c59a3142175b1665cd51ee |
| 47181 | agentuserfordcorp | 42d5bfc9e760f6582b77774eae7c04a4 |

---

**👥 Students (668 = คุณ)**

| RID       | Username       | NTLM Hash                            |
| --------- | -------------- | ------------------------------------ |
| 47161     | student661     | 0b4ee5c0acac650378e0d34016e45a42     |
| 47162     | student662     | e9ab809f8b9e635054eeff84aac60a42     |
| 47163     | student663     | bc5736944fd7103df01e688120e25fad     |
| 47164     | student664     | adcfbf1905ed272ecf0b6cce08eae7b7     |
| 47165     | student665     | 9e0e8a19ecf7ffff2fc6ea5332d08a0d     |
| 47166     | student666     | 99c2dcfe2112e34d37cfdf35b08ac036     |
| 47167     | student667     | b8698c63b4584b0cc59093b16c5439d7     |
| **47168** | **student668** | **657f2a7b75984bddca2beb88fc8f8bbe** |
| 47169     | student669     | 8a4f8f743c4e0a97f557189016a2dc84     |
| 47170     | student670     | accf82d5c217b49c811a785750344fef     |
| 47171     | student671     | e605394951309b726dc9dd85b2c04ec0     |
| 47172     | student672     | 9eb49aaf2362fcdaa0fc3ad366597ba1     |
| 47173     | student673     | b2174d87c3c999d338bb1160cc2522c0     |
| 47174     | student674     | fcd59cd1a8a94a2e02fc18d5f8aabef5     |
| 47175     | student675     | 40eef03db09aacc4ed7cb1e0d5547265     |
| 47176     | student676     | fbfdfc7e20361c4a1ad3b6a8c3282de3     |
| 47177     | student677     | 5c7d41ce33a83584a7a846b6fec47ca8     |
| 47178     | student678     | f019d198d19d41091ec0a7e59d7e88b4     |
| 47179     | student679     | 17ceead61e5dbfcd7b83f5e5ce0736af     |
| 47180     | student680     | 156f1804ccc9f420b84367981062c0c0     |

```
dollarcorp.moneycorp.local
S-1-5-21-719815819-3726368948-3917688648

moneycorp.local
S-1-5-21-335606122-960912869-3279953914
```



### Trust Keys ทั้งหมดที่ได้มา

| Domain             | Direction | rc4_hmac_nt                      | aes256_hmac                                                      |
| ------------------ | --------- | -------------------------------- | ---------------------------------------------------------------- |
| **EUROCORP.LOCAL** | **[In]**  | 8dcfee918b47ef114e831d49b53b7704 | b850850c4d5e89db1f88996fa26137a092ce659b62c6cd8bebc6fcd86a1a70e9 |
| MONEYCORP.LOCAL    | [In]      | b499446eaf92ddca0ce4e465f10b56fb | e4a9de8c8e05d175d4a0b5361ec9a1390eadc434dd5f2eb93568264c01e59a12 |
| US.DOLLARCORP      | [In]      | 0fe68566292b9c7f5c5cdddb20c515d7 | 0299b25453a0f98015ca8ad7d35511f50ea790f44526930cd40b87d6a8dd3893 |


```
         * Username : DCORP-ADMINSRV$                                                                                                                                 * Domain   : dollarcorp.moneycorp.local                                                                                                                      * Password : Q:hFT'!FUXP6E_2)CK dxm2vl*'N>a;z-NIMogeiBtHMtjgw@,Lx:YD.="5G[e  Y+wN@^44>IT@sd^DxQ4HWRY6%208?lTEbU`u.H0d%zYIW/d@QaT7Ztd'                        * Key List :                                                                                                                                                   des_cbc_md4       82ecf869176628379da0ae884b582c36fc2215ef7e8e3e849d720847299257ff                                                                           des_cbc_md4       3f3532b2260c2851bf57e8b5573f7593                                                                                                           des_cbc_md4       b5f451985fd34d58d5120816d31b5565                                                                                                           des_cbc_md4       b5f451985fd34d58d5120816d31b5565                                                                                                           des_cbc_md4       b5f451985fd34d58d5120816d31b5565                                                                                                           des_cbc_md4       b5f451985fd34d58d5120816d31b5565                                                                                                           des_cbc_md4       b5f451985fd34d58d5120816d31b5565 
```