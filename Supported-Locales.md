The [locale-to-number.js](https://github.com/fromScratchStudioGr/locale-to-number.js) library aims to support the following locales at the time of release:

| Locale | Language   | Region             | String Example | Decimal Literal Example | Supported |
|--------|------------|--------------------|----------------|-------------------------|-------------------------|
| ar     | Arabic     | -                  | ١٬٢٣٤٬٥٦٧٫٨٩   | 1234567.89              | :x:
| ar-SA  | Arabic     | Saudi Arabia       | ١٬٢٣٤٬٥٦٧٫٨٩   | 1234567.89              | :x:
| bn     | Bangla     | -                  | ১২,৩৪,৫৬৭.৮৯   | 1234567.89              |:x:
| bn-BD  | Bangla     | Bangladesh         | ১২,৩৪,৫৬৭.৮৯   | 1234567.89              |:x:
| bn-IN  | Bangla     | India              | ১২,৩৪,৫৬৭.৮৯   | 1234567.89              |:x:
| cs     | Czech      | -                  | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| cs-CZ  | Czech      | Czech Republic     | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| da     | Danish     | -                  | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| da-DK  | Danish     | Denmark            | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| de     | German     | -                  | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| de-AT  | German     | Austria            | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| de-CH  | German     | Switzerland        | 1'234'567.89   | 1234567.89              |:heavy_check_mark:
| de-DE  | German     | Germany            | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| el     | Greek      | -                  | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| el-GR  | Greek      | Greece             | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| en     | English    | -                  | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| en-AU  | English    | Australia          | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| en-CA  | English    | Canada             | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| en-GB  | English    | United Kingdom     | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| en-IE  | English    | Ireland            | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| en-IN  | English    | India              | 12,34,567.89   | 1234567.89              |:heavy_check_mark:
| en-NZ  | English    | New Zealand        | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| en-US  | English    | United States      | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| en-ZA  | English    | South Africa       | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| es     | Spanish    | -                  | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| es-AR  | Spanish    | Argentina          | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| es-CL  | Spanish    | Chile              | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| es-CO  | Spanish    | Columbia           | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| es-ES  | Spanish    | Spain              | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| es-MX  | Spanish    | Mexico             | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| es-US  | Spanish    | United States      | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| fi     | Finish     | -                  | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| fi-FI  | Finish     | Finland            | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| fr     | French     | -                  | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| fr-BE  | French     | Belgium            | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| fr-CA  | French     | Canada             | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| fr-CH  | French     | Switzerland        | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| fr-FR  | French     | France             | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| he     | Hebrew     | -                  | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| he-IL  | Hebrew     | Israel             | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| hi     | Hindi      | -                  | 12,34,567.89   | 1234567.89              |:heavy_check_mark:
| hi-IN  | Hindi      | India              | 12,34,567.89   | 1234567.89              |:heavy_check_mark:
| hu     | Hungarian  | -                  | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| hu-HU  | Hungarian  | Hungary            | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| id     | Indonesian | -                  | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| id-ID  | Indonesian | Indonesia          | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| it     | Italian    | -                  | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| it-CH  | Italian    | Switzerland        | 1'234'567.89   | 1234567.89              |:heavy_check_mark:
| it-IT  | Italian    | Italy              | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| jp     | Japanese   | -                  | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| jp-JP  | Japanese   | Japan              | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| ko     | Korean     | -                  | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| ko-KR  | Korean     | Republic of Korea  | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| nl     | Dutch      | -                  | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| nl-BE  | Dutch      | Belgium            | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| nl-NL  | Dutch      | The Netherlands    | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| no     | Norwegian  | -                  | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| no-NO  | Norwegian  | Norway             | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| pl     | Polish     | -                  | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| pl-PL  | Polish     | Poland             | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| pt     | Portugese  | -                  | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| pt-BR  | Portugese  | Brazil             | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| pt-PT  | Portugese  | Portugal           | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| ro     | Romanian   | -                  | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| ro-RO  | Romanian   | Romania            | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| ru     | Russian    | -                  | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| ru-RU  | Russian    | Russian Federation | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| sk     | Slovak     | -                  | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| sk-SK  | Slovak     | Slovakia           | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| sv     | Swedish    | -                  | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| sv-SE  | Swedish    | Sweden             | 1 234 567,89   | 1234567.89              |:heavy_check_mark:
| ta     | Tamil      | -                  | 12,34,567.89   | 1234567.89              |:heavy_check_mark:
| ta-IN  | Tamil      | India              | 12,34,567.89   | 1234567.89              |:heavy_check_mark:
| ta-LK  | Tamil      | Sri Lanka          | 12,34,567.89   | 1234567.89              |:heavy_check_mark:
| th     | Thai       | -                  | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| th-TR  | Thai       | Thailand           | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| tr     | Turkish    | -                  | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| tr-TR  | Turkish    | Turkey             | 1.234.567,89   | 1234567.89              |:heavy_check_mark:
| zh     | Chinese    | -                  | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| zh-CN  | Chinese    | China              | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| zh-HK  | Chinese    | Hong Kong          | 1,234,567.89   | 1234567.89              |:heavy_check_mark:
| zh-TW  | Chinese    | Taiwan             | 1,234,567.89   | 1234567.89              |:heavy_check_mark:

