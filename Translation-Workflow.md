## Finding untranslated messages in de.po
```
pcregrep -nM 'msgstr ""\n\n' po/de.po
```