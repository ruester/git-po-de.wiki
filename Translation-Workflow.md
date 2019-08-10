## Finding untranslated messages in de.po
```
pcregrep -nM 'msgstr ""\n\n' po/de.po
```

## Check for long lines in de.po
```
grep '.\{80\}' po/de.po
# or: awk 'length>79' po/de.po
```