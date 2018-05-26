# Make Redirector use TCP instead of SSL

find and replace following patterns:

## 2015 Client

`6A 01 BE D0 DF B2 00 89  74 24 3C 52 89 4C 24 3C`

to

`6A 00 BE D0 DF B2 00 89  74 24 3C 52 89 4C 24 3C`

## 2010 Client and Server

`6A 01 50 51 8D 4B 0C E8  4F EF FF FF 5F 5E 5D 5B`

to

`6A 00 50 51 8D 4B 0C E8  4F EF FF FF 5F 5E 5D 5B`