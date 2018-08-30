cscout make.cs 
more scripts/basic/fixdep
more scripts/basic/fixdep.c
cscout make.cs 
vi /usr/include/x86_64-linux-gnu/bits/unistd.h
vi make.cs make-inc.cs
cp make.cs make-inc.cs
vi make-inc.cs
cscout -E make-inc.cs >foo.c
vi foo.c
more scripts/basic/fixdep.c
vi /usr/include/x86_64-linux-gnu/bits/unistd.h
vi foo.c
 
cscout make.cs 
vi .cscout/csmake-post-defs.h 


csmake clean && csmake -j7
