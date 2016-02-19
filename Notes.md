# Additional notes on installing Salt from source

## Fedora 22 (root)

<pre>
$  yum -y groupinstall "Development Tools" ; yum -y install zeromq-devel msgpack msgpack-devel python-msgpack

\#  if "yum info python-tornado" is not version 4.3 or greater, remove python-tornado
$  yum erase python-tornado
$  pip install --upgrade pip
$  pip install tornado
</pre>
##  Fedora 23 (root)

The same as above, except for that python-tornado >= 4.3, so no need to install tornado using pip.


