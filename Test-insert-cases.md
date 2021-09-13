# Insert test caces

## Common insert

```xml
<insert id="TestCommonInsert" parameter="row">
    insert t_table(t_char, t_bool) values( #{row.TChar}, #{row.TBool} );
</insert>
```

## Insert bind return filed

```xml
<insert id="TestInsertBindFiled" parameter="row" selectKey="id">
    insert t_table(t_char, t_bool) values( #{row.TChar}, #{row.TBool} ) returning id;
</insert>
```

## Insert and return fileds
```xml
<insert id="TestInsertReturnFields" parameter="row" selectKey="id">
    insert t_table(t_char, t_bool) values( #{row.TChar}, #{row.TBool} ) returning id;
</insert>
```

