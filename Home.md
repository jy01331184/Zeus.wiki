Welcome to the Zeus wiki!
### how it works
take android 6.0 for example.<br>
summary of [art_method.h](http://androidxref.com/6.0.0_r1/xref/art/runtime/art_method.h "Markdown") &
[class.h](http://androidxref.com/6.0.0_r1/xref/art/runtime/mirror/class.h "Markdown")

**art_method.h**
```c
  GcRoot<mirror::Class> declaring_class_;
  GcRoot<mirror::PointerArray> dex_cache_resolved_methods_;
  GcRoot<mirror::ObjectArray<mirror::Class>> dex_cache_resolved_types_;

  uint32_t access_flags_;
  uint32_t dex_code_item_offset_;
  uint32_t dex_method_index_;
  uint32_t method_index_;

  struct PACKED(4) PtrSizedFields {
    void* entry_point_from_interpreter_;
    void* entry_point_from_jni_;
    void* entry_point_from_quick_compiled_code_;
  } ptr_sized_fields_;
```
**class.h**
```c
HeapReference<ClassLoader> class_loader_;
HeapReference<Class> component_type_;
HeapReference<DexCache> dex_cache_;
HeapReference<ObjectArray<String>> dex_cache_strings_;
HeapReference<IfTable> iftable_;
HeapReference<String> name_;
HeapReference<Class> super_class_;
HeapReference<Class> verify_error_class_;
HeapReference<PointerArray> vtable_;
uint32_t access_flags_;
uint64_t direct_methods_;
uint64_t ifields_;
uint64_t sfields_;
uint64_t virtual_methods_;
uint32_t class_size_;
pid_t clinit_thread_id_;
int32_t dex_class_def_idx_;
int32_t dex_type_idx_;
```

for patch method A and target method B,all the fields should be subsitute between A and B except *__method_index__*.
(for that the patch method class is in a different classloader with the target method)

and for java reflect invocation, we should write the *__super_class__* field in A class to NULL which can avoid 
"*__java.lang.IllegalArgumentException: Expected receiver of type xxx, but got xx__*" Exception

see [reflection-inl.h#VerifyObjectIsClass](http://androidxref.com/6.0.0_r1/xref/art/runtime/reflection-inl.h#103 "Markdown")

**how to know how much bytes a art_method hold?** <br>
**how to know the offset of field 'method_index' in art_method?** <br>
**how to know the offset of field 'super_class' in class?**<br>
see [IZeusMethodStruct](https://github.com/jy01331184/Zeus/blob/master/zeus/src/main/java/com/zeus/core/size/IZeusMethodStruct.java "Markdown") and it's implements.


### how to use


