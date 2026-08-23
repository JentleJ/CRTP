**Enumerate following for the dollarcorp domain:**
	– ACL for the Domain Admins group
	![[Pasted image 20260823161007.png]]
	
	– ACLs where studentx has interesting permissions 
	
	
**Analyze the permissions for studentx in BloodHound UI**

> student668 เป็นแค่ User ธรรมดา แต่ผ่าน **RDPUsers** ทำให้มีสิทธิ์เยอะมากครับ โดยเฉพาะ

| เป้าหมาย              | สิทธิ์             | ใช้ทำอะไร                   |
| --------------------- | ------------------ | --------------------------- |
| CONTROL/SUPPORT Users | GenericAll         | รีเซ็ต Password, Kerberoast |
| APPLOCKER GPO         | GenericAll         | แก้ Applocker rules         |
| Cert Templates        | Enroll + WriteDacl | AD CS Attack (LO21)         |