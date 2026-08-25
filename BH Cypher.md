#### หา Kerberoastable ทั้งหมด
```cypher
MATCH (u:User {hasspn: true}) RETURN u
```

#### หาเฉพาะ Kerberoastable ที่เป็น DA ด้วย (อันตรายสุด)
```cypher
MATCH (u:User {hasspn: true})-[:MemberOf*1..]->(g:Group)
WHERE g.name =~ "(?i)domain admins.*"
RETURN u.name, u.serviceprincipalnames
```