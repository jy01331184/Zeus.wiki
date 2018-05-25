Welcome to the Zeus wiki!
### how it works
take android 6.0 for example.<br>
summary of [art_method.h](http://androidxref.com/6.0.0_r1/xref/art/runtime/art_method.h "Markdown") &
[class.h](http://androidxref.com/6.0.0_r1/xref/art/runtime/mirror/class.h "Markdown")

<img src="https://github.com/jy01331184/Zeus/blob/master/image/method.png?raw=true">
<img src="https://github.com/jy01331184/Zeus/blob/master/image/class.png?raw=true">

for patch method A and target method B,all the fields should be subsitute between A and B except *__method_index__*.
(for that the patch method class is in a different classloader with the target method)

and for java reflect invocation, we should write the *__super_class__* field in A class to NULL which can avoid 
"*__java.lang.IllegalArgumentException: Expected receiver of type xxx, but got xx__*" Exception

see [reflection-inl.h#VerifyObjectIsClass](http://androidxref.com/6.0.0_r1/xref/art/runtime/reflection-inl.h#103 "Markdown")



### how to use


