`
create table t (x int, y char(0)) engine=tokudb
`

`
alter table t drop column y
`
would crash TokuDB in its column drop function.