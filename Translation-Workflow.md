## Install po-helper script
```
# needed to be execute only once
git checkout git-po/po-helper -- .
git reset HEAD .
```

## Prepare po/de.po for translation
```
./utils/po-helper.sh update po/de.po
git commit --signoff -a -m "Update de.po for new translations"
# start translating po/de.po
```

## Check if everything was translated
```
rm po/core-de.po po/core.pot
./utils/po-helper.sh check po/de.po
git commit --signoff -a -m "l10n: de.po: Update German translation"
# squash both commits for pull request to git-l10n/git-po.git
```

## Finding untranslated messages in de.po
```
pcregrep -nM 'msgstr ""\n\n' po/de.po
```

## Check for long lines in de.po
```
grep '.\{80\}' po/de.po
# or: awk 'length>79' po/de.po
```