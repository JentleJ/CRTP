## Basic Enumeration

```cypher
// นับ User ทั้งหมด
MATCH (u:User) RETURN count(u)

// หา Domain Admins ทั้งหมด
MATCH (u:User)-[:MemberOf*1..]->(g:Group)
WHERE g.name =~ "(?i)domain admins.*"
RETURN u.name, u.enabled

// หา Domain Controllers
MATCH (c:Computer)-[:MemberOf*1..]->(g:Group)
WHERE g.name =~ "(?i)domain controllers.*"
RETURN c.name, c.operatingsystem

// หา Computer ทั้งหมดพร้อม OS
MATCH (c:Computer) RETURN c.name, c.operatingsystem ORDER BY c.operatingsystem

// หา User ที่ Description มีคำว่า password (บ่อยมากที่ admin ใส่ไว้)
MATCH (u:User)
WHERE u.description =~ "(?i).*(pass|pwd|cred|secret).*"
RETURN u.name, u.description

// หา User ที่ Password ไม่มีวันหมดอายุ
MATCH (u:User)
WHERE u.pwdneverexpires = true AND u.enabled = true
AND NOT u.name =~ "(?i)krbtgt.*"
RETURN u.name, u.pwdlastset ORDER BY u.pwdlastset

// หา User ที่ไม่ได้ login มากกว่า 90 วัน
MATCH (u:User)
WHERE u.enabled = true
AND u.lastlogontimestamp < (timestamp() - 7776000000)
RETURN u.name, u.lastlogontimestamp ORDER BY u.lastlogontimestamp
```

---

## Kerberoasting

```cypher
// หา Kerberoastable ทั้งหมด
MATCH (u:User {hasspn: true})
RETURN u.name, u.serviceprincipalnames, u.enabled, u.admincount
ORDER BY u.admincount DESC

// [JACKPOT] Kerberoastable ที่เป็น DA ด้วย → crack แล้วได้ DA ทันที
MATCH (u:User {hasspn: true})-[:MemberOf*1..]->(g:Group)
WHERE g.name =~ "(?i)domain admins.*"
RETURN u.name, u.serviceprincipalnames

// Kerberoastable ที่มี admincount=1
MATCH (u:User {hasspn: true, admincount: 1, enabled: true})
RETURN u.name, u.serviceprincipalnames, u.pwdlastset
```

---

## AS-REP Roasting

```cypher
// หา AS-REP Roastable ทั้งหมด (ไม่ต้องมี cred เลยก็ได้ hash!)
MATCH (u:User {dontreqpreauth: true, enabled: true})
RETURN u.name, u.admincount, u.pwdlastset

// AS-REP Roastable ที่เป็น DA ด้วย → game over ทันที
MATCH (u:User {dontreqpreauth: true})-[:MemberOf*1..]->(g:Group)
WHERE g.name =~ "(?i)domain admins.*"
RETURN u.name
```

---

## Path Finding

```cypher
// เส้นทางสั้นสุดจาก User ไป DA (เปลี่ยน username ด้วย)
MATCH p=shortestPath(
  (u:User {name: "STUDENT668@DOLLARCORP.MONEYCORP.LOCAL"})-[*1..15]->(g:Group)
)
WHERE g.name =~ "(?i)domain admins.*"
RETURN p

// ทุก User ที่มีเส้นทางไปถึง DA พร้อมระยะทาง
MATCH p=shortestPath(
  (u:User {enabled: true})-[*1..10]->(g:Group)
)
WHERE g.name =~ "(?i)domain admins.*"
RETURN u.name, length(p) AS steps ORDER BY steps

// เส้นทางจาก Computer ที่ยึดได้ไปถึง DA
MATCH p=shortestPath(
  (c:Computer {name: "DCORP-CI.DOLLARCORP.MONEYCORP.LOCAL"})-[*1..10]->(g:Group)
)
WHERE g.name =~ "(?i)domain admins.*"
RETURN p

// เส้นทางจาก Owned nodes ทั้งหมดไป DA
MATCH p=shortestPath(
  (n {owned: true})-[*1..10]->(g:Group)
)
WHERE g.name =~ "(?i)domain admins.*"
RETURN p

// เส้นทางไป High Value Targets ทั้งหมด
MATCH p=shortestPath(
  (u:User {enabled: true})-[*1..10]->(n {highvalue: true})
)
RETURN u.name, n.name, length(p) AS steps ORDER BY steps LIMIT 20
```

---

## ACL / Permissions

```cypher
// หา GenericAll บน High Value Objects
MATCH (u)-[:GenericAll]->(n {highvalue: true})
WHERE u.enabled = true
RETURN u.name, n.name, labels(n)

// หา WriteDACL บน Domain → เพิ่มสิทธิ์ DCSync ให้ตัวเองได้
MATCH (u)-[:WriteDacl]->(d:Domain)
RETURN u.name, d.name

// หา User ที่มีสิทธิ์ DCSync
MATCH (n)-[:DCSync|GetChanges|GetChangesAll]->(d:Domain)
WHERE NOT n.name =~ "(?i)(domain controllers|administrators|enterprise admins).*"
RETURN n.name, type(n), d.name

// หาสิทธิ์ทั้งหมดของ User คนนึง
MATCH (u:User {name: "STUDENT668@DOLLARCORP.MONEYCORP.LOCAL"})-[r]->(n)
RETURN type(r), n.name, labels(n) ORDER BY type(r)

// หา User ที่เขียน GPO ได้ → เพิ่มตัวเองเป็น local admin บนทุกเครื่องได้
MATCH (u)-[:GenericWrite|GenericAll|Owns|WriteDacl|WriteOwner]->(g:GPO)
WHERE u.enabled = true
RETURN u.name, g.name
```

---

## Local Admin

```cypher
// หาเครื่องที่ User คนนี้เป็น Local Admin
MATCH (u:User {name: "STUDENT668@DOLLARCORP.MONEYCORP.LOCAL"})-[:AdminTo]->(c:Computer)
RETURN c.name, c.operatingsystem

// หาเครื่องที่เป็น Admin ผ่าน Group (ครอบคลุมกว่า)
MATCH (u:User {name: "STUDENT668@DOLLARCORP.MONEYCORP.LOCAL"})-[:MemberOf*1..]->(g:Group)-[:AdminTo]->(c:Computer)
RETURN g.name, c.name

// หา User ที่เป็น Local Admin บนหลายเครื่อง
MATCH (u:User {enabled: true})-[:AdminTo]->(c:Computer)
WITH u, count(c) AS adminCount WHERE adminCount > 3
RETURN u.name, adminCount ORDER BY adminCount DESC
```

---

## Delegation

```cypher
// หา Unconstrained Delegation (ไม่รวม DC)
MATCH (c:Computer {unconstraineddelegation: true, enabled: true})
WHERE NOT c.name =~ "(?i).*-dc.*"
RETURN c.name, c.operatingsystem

// หา Constrained Delegation ทั้งหมด
MATCH (n)-[:AllowedToDelegate]->(c:Computer)
RETURN n.name, labels(n), n.allowedtodelegate, c.name

// Constrained Delegation ไปที่ DC → อันตรายมาก
MATCH (n)-[:AllowedToDelegate]->(c:Computer)
WHERE c.name =~ "(?i).*-dc.*"
RETURN n.name, labels(n), n.allowedtodelegate

// RBCD → ใครเขียน msDS-AllowedToActOnBehalfOf ได้บ้าง
MATCH (u)-[:GenericWrite|GenericAll|WriteProperty|Owns]->(c:Computer)
WHERE u.enabled = true
RETURN u.name, labels(u), c.name
```

---

## Domain Trust

```cypher
// Trust ทั้งหมดใน Forest
MATCH (d1:Domain)-[r:TrustedBy|Trusts]->(d2:Domain)
RETURN d1.name, type(r), d2.name, r.transitive, r.sidfiltering

// Foreign Users ใน Group ของ Domain นี้
MATCH (u:User)-[:MemberOf]->(g:Group)
WHERE NOT u.domain = g.domain
RETURN u.name, u.domain, g.name, g.domain

// เส้นทางข้าม Domain ไปถึง Enterprise Admins
MATCH p=shortestPath(
  (u:User {enabled: true})-[*1..15]->(g:Group)
)
WHERE g.name =~ "(?i)enterprise admins.*"
RETURN p
```

---

## Sessions (DA อยู่ที่ไหน)

```cypher
// หาเครื่องที่ DA มี Session อยู่ตอนนี้
MATCH (u:User)-[:MemberOf*1..]->(g:Group),
      (u)-[:HasSession]->(c:Computer)
WHERE g.name =~ "(?i)domain admins.*"
RETURN u.name, c.name

// [JACKPOT] เครื่องที่เราเป็น Admin + DA มี Session อยู่ด้วย → ไปที่นี่แล้วได้ DA เลย
MATCH (me:User {name: "STUDENT668@DOLLARCORP.MONEYCORP.LOCAL"})-[:AdminTo]->(c:Computer)
MATCH (da:User)-[:MemberOf*1..]->(g:Group {name: "DOMAIN ADMINS@DOLLARCORP.MONEYCORP.LOCAL"})
MATCH (da)-[:HasSession]->(c)
RETURN c.name, da.name AS DAOnMachine
```

---

## AD CS

```cypher
// ESC1 — Template ที่ขอ cert ในฐานะใครก็ได้
MATCH (t:CertTemplate)
WHERE t.enrolleesuppliessubject = true
AND t.authenticationenabled = true
AND t.requiresmanagerapproval = false
RETURN t.name

// Template ที่ Domain Users Enroll ได้ (ทุกคนทำได้!)
MATCH (g:Group)-[:Enroll|GenericAll|AllExtendedRights]->(t:CertTemplate)
WHERE g.name =~ "(?i)domain users.*"
AND t.authenticationenabled = true
RETURN t.name, t.ekus

// ใครอ่าน LAPS Password ได้
MATCH (u)-[:ReadLAPSPassword]->(c:Computer)
RETURN u.name, labels(u), c.name
```