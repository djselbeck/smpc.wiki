# Translating SMPC to another language

Open `harbour-smpc.pro` and add your language to the `TRANSLATIONS` variable:

~~~
TRANSLATIONS += $${TARGET}_fr.ts
~~~

Save the changes and generate the translation file with `lupdate(1)`:

~~~
lupdate harbour-smpc.pro
~~~

Translate the generated `harbour-smpc_fr.ts` file.  `linguist(1)` can be used to ease-up translation:

~~~
linguist harbour-smpc_fr.ts
~~~

When done, the file must be compiled with `lrelease(1)`:

~~~
lrelease harbour-smpc.pro
~~~

Ensure the compiled `harbour-smpc_fr.qm` file is referenced in `translations.qrc`.
