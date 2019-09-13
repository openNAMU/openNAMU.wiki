* [[ko:API]]
<code>/api/raw/{{문서명}}</code>
== 개요 ==
기본적인 API 입니다. 

== 설명 ==
* 만약 ACL 조건에 충족할 때
** 만약 문서가 있을 때
*** <code>{ title : {{문서명}}, "data" : {{내용}} }</code>을 리턴
** 없을 때
*** <code>{}</code>을 리턴
* 않을 때
** <code>{}</code>을 리턴