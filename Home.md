```
trac-admin my-trac initenv

git submodule add https://github.com/hilbix/tracinfosnippetplugin.git
( cd tracinfosnippetplugin && python3 setup.py bdist_egg )

ln -s --relative tracinfosnippetplugin/dist/*.egg my-trac/plugins/
```

in `my-trac/conf/trac.ini` add:

```
[components]
InfoSnippet.* = enabled

[infosnippet]
box = all
nav = all
```

`all` also can be `ticket`, `wiki`, or `none`
- see also <https://trac-hacks.org/wiki/InfoSnippetPlugin>