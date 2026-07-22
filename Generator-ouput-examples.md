Randomize Everything uses 'generators' to produce randomized content. These can be as simple as selecting a random item from a list to complex regular expression magic.

Of course, you probably want to try before you buy, so here's examples of what each generator outputs.

## Strings

### Random string (alphabetical)
Generates a string composed only of uppercase and lowercase letters. 

The length of the generated string can be changed using the ['String length' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#string-length).

Example outputs:

- `vQmLpOXEREQtQtRzCqjlsZLfKsixsXly`
- `axzowUSioHcmNAMGzvCTEqDhHXgqPDhv`
- `ocGMkZYtGXwhgMvEcmlVwijbhBmLnteg`
- `dJMtTjWMtwFkYSxlAKsjeKWTjKEspFoA`
- `mPKKmETwReLAwqfJdVKGbYcwXdVJNyBB`

### Random string (alphanumeric)
Generates a string composed of uppercase letters, lowercase letters and digits.

The length of the generated string can be changed using the ['String length' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#string-length).

Example outputs:

- `J7GPSbgBAqbET5bYUr0dYJdIHXwGiihQ`
- `R6hcsKu47JeNF4BS0jyEVwwXE0QAtdOu`
- `fjlxQeHC5OpJsacAuB4PqA8IlWVYRHTx`
- `IaWuDfVnSZuE3atvK0eSSheGNOgWckZO`
- `S7hjBsvVLeFVZwY10NEjrO3zyZ1241WU`

### Random string (password-like)
Generates a string composed of uppercase letters, lowercase letters, digits and a variety of punctuation.

The length of the generated string can be changed using the ['String length' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#string-length).

Example outputs:

- `&_D([L*[W?t{iEM4e^gp|,"t.1P;*Y)W`
- `+£.F(|luK<^ME:Zt_@FXp/*^L-guA(5x`
- `Ypd-%-n[qqoy)pb)WG63U%]Jb7oBZWA6`
- `S3Ob"^^|K|£x8k%?_R{o(gv$)buR;vy@`
- `u@A9f2F£DV"&mO#Bc%dQB%^nSA&.3Dj-`

### Random letter
Generates a single, uppercase letter of the English alphabet. Magical.

Example outputs:

- `R`
- `E`
- `R`
- `B`
- `U`

### Random sentence (Lorem Ipsum)
Generates a single sentence of placeholder Lorem Ipsum, using the [lorem-ipsum package](https://www.npmjs.com/package/lorem-ipsum).

Example outputs:

- `Cillum dolore ut proident fugiat officia et incididunt adipisicing anim.`
- `Amet nostrud exercitation et proident id Lorem consequat irure anim laboris sunt ad.`
- `Non officia pariatur id commodo adipisicing exercitation cupidatat ad culpa amet non elit.`
- `Dolore ullamco occaecat aliqua do dolor excepteur elit exercitation laborum eu.`
- `Minim ad dolor duis laborum aliquip voluptate commodo tempor tempor dolor laborum dolor.`

### Random paragraph (Lorem Ipsum)
Generates a single paragraph of placeholder Lorem Ipsum, using the [lorem-ipsum package](https://www.npmjs.com/package/lorem-ipsum).

Example outputs:

- `Ullamco ea aute esse nostrud amet culpa mollit adipisicing id velit velit laboris aute. Do amet sint ea id. Sunt ea elit dolore laboris ea anim sit id eu consequat. Ad culpa dolore anim aliqua occaecat duis deserunt consectetur tempor ea cillum veniam ad duis.`
- `Proident sint eiusmod cillum est exercitation ullamco ipsum excepteur consectetur deserunt do exercitation sit. Labore Lorem ex dolor esse Lorem non velit fugiat. Officia officia ullamco officia culpa labore ullamco consequat. Dolor ad cillum laborum occaecat fugiat duis tempor. Do non aliqua est proident nisi fugiat voluptate magna voluptate. Occaecat laboris cupidatat tempor qui proident elit laborum cillum eiusmod et est aute voluptate officia.`
- `Eiusmod tempor non excepteur aliqua ullamco ullamco pariatur. Amet consequat dolor et pariatur amet eu veniam ex irure enim esse fugiat. Tempor enim elit esse officia reprehenderit voluptate ex ad dolore.`
- `Sit culpa laboris exercitation reprehenderit reprehenderit voluptate quis. Sunt ullamco eiusmod officia velit aute excepteur minim ex minim amet. Consequat eu consectetur nisi aute.`
- `Magna nulla in qui do consectetur. Magna excepteur ea qui id esse velit est sit quis Lorem ullamco reprehenderit culpa laborum. Ea excepteur proident consequat exercitation minim minim proident.`

## Numbers

### Random whole number
Generates an integer between a defined minimum and maximum.

By default, you are asked for a minimum and maximum each time. You can turn this off with the ['Insert numbers without prompting' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#insert-numbers-without-prompting). The default minimum and maximum can be set using the ['Default number range' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#default-number-range).

Example outputs:

- `61`
- `70`
- `91`
- `46`
- `67`

### Random decimal number
Generates a float between a defined minimum and maximum.

By default, you are asked for a minimum and maximum each time. You can turn this off with the ['Insert numbers without prompting' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#insert-numbers-without-prompting). The default minimum and maximum can be set using the ['Default number range' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#default-number-range). The number of decimal places generated can be configured using the ['Decimal places' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#decimal-places).

Example outputs:

- `55.52347`
- `57.01503`
- `55.95160`
- `99.29854`
- `27.42158`

### Random binary number
Generates an binary integer between a defined minimum and maximum... but in binary!

> **Note:** Binary integer generation only supports positive numbers.

By default, you are asked for a minimum and maximum each time. You can turn this off with the ['Insert numbers without prompting' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#insert-numbers-without-prompting). The default minimum and maximum can be set using the ['Default number range' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#default-number-range).

Example outputs:

- `0111000`
- `0110011`
- `1000100`
- `0010111`
- `0011000`

## Machine addresses

### Random IPv4 address
Generates a random IPv4 address.

Example outputs:

- `160.33.144.46`
- `42.255.46.136`
- `114.133.240.120`
- `41.69.254.41`
- `99.9.140.227`

### Random IPv6 address
Generates a random IPv6 address. 

> **Note:** This generator only produces fully-qualified IPv6 addresses. It doesn't generate shorthand addresses like `59b0::1ad4:44:8d5:f2bd` or accommodate special uses included into the spec, like `::1`.

Example outputs:

- `c94f:e5a3:3a60:81ca:1853:e5d9:d6a8:3d93`
- `57f6:a8e5:f91b:9f5d:065d:ee26:8111:ca32`
- `4cd5:0f70:ffcd:e68a:dc4c:bc4b:35a7:76a7`
- `bfe6:fea3:ecd7:7eb7:71e7:8e84:d92b:b873`
- `3f06:a4c2:b440:0387:4cb7:8bc9:6fca:6425`

### Random MAC address (48-bit)
Generates a random 48-bit MAC address.

Example outputs:

- `DB:D6:B5:A9:65:2A`
- `B7:A9:9D:9B:7A:68`
- `C2:0D:A3:FF:3E:C5`
- `92:43:AF:BE:C7:A9`
- `E5:00:99:FB:57:2A`

### Random MAC address (64-bit)
Generates a random 64-bit MAC address.

Example outputs:

- `46:F9:F8:DC:E8:13:18:31`
- `21:CD:A2:39:43:CD:31:A3`
- `B5:34:31:DA:9C:A3:99:A4`
- `6A:14:8D:EE:E8:D6:74:9D`
- `1C:7F:4F:99:C3:36:52:79`

## UUIDs

### Random UUID (v4)
Generates a random, v4 spec-compliant UUID.

Example outputs:

- `4181b217-d34f-4e47-9a5d-89a414dd4b94`
- `35811e99-89d1-4f5f-a651-d8325f95eceb`
- `121adc5b-1acd-4e23-a8f0-3f0c464cfb20`
- `ba40c9fd-7aee-476d-b221-03f89f4eeda4`
- `599676ad-199f-4d3f-b3e3-e1dc9a921d98`

## Hashes

### Random MD5 hash
Generates a random MD5 hash.

Example outputs:

- `895bfb18066b6bb450b95bdea4b84d70`
- `c04265ba7cf5a8e3d0b8b4dcaee3cc8a`
- `4b2fae057a8cf10bc1114fdd8f20f0d2`
- `e9ac1f228e3bf7b92456825121ac7335`
- `390528242c208011a96bdef0e366912a`


### Random SHA-1 hash
Generates a random SHA-1 hash.

Example outputs:

- `02e476e1311da1370e886127e6dfe60424b9eb01`
- `857870debac9f836ef930c4905a3585578407dbe`
- `5e241275ba2b62aefd4b497c72b6cbf32698939d`
- `a588e232eeaecadda9ad1532db6abdac5a8ad36b`
- `513a91d6e90ff37056ca82ca6a10d3ac57eaf462`


### Random SHA-256 hash
Generates a random SHA-256 hash.

Example outputs:

- `3b7134baaa39bc7b0ed0d533de3f53fb4f6a6ef4a1eedc2cffe228e3999c3ff8`
- `ab038f89c5a63ca344718917743e00d5644258c0450966608e6f742ed78803e0`
- `480393e13b2b481955635338450291ef820759b1c953f8c343b604d4920950af`
- `bd893ad1b416f6eb643bc8ed3cb9cb745526031906ee9d3c4cb7b7484eaef34f`
- `f14eccb945c6ca6ad513f31e8fe3663d7aea1b91df174d2f5a795acaa26b45d8`

## Dates and times

### Random date
By default, generates a date in the `YYYY-MM-DD` (ISO 8601) format. This can be changed in extension settings to use the DD/MM/YYYY format or U.S. MM/DD/YYYY format.

The minimum and maximum years can be set using the ['Earliest possible year'](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#earliest-possible-year) and ['Latest possible year' settings](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#latest-possible-year).

Example outputs of YYYY-MM-DD format:

- `2035-01-22`
- `2054-01-15`
- `1960-06-13`
- `2099-05-24`
- `2001-02-07`

Example outputs of DD/MM/YYYY format:

- `30/06/1965`
- `06/01/2033`
- `05/04/2044`
- `25/06/2036`
- `04/09/1922`

Example outputs of MM/DD/YYYY format:

- `12/04/2038`
- `11/06/2018`
- `06/30/1911`
- `11/20/1970`
- `01/23/1935`

### Random time
By default, generates a time in the `HH:MM:SS` (ISO 8601) format, using the 24-hour clock. This can be changed to the 12-hour clock in extension settings.

The presence of seconds can additionally be disabled in extension settings.

Example outputs of 24-hour clock with seconds:

- `18:15:24`
- `11:02:09`
- `00:32:14`
- `17:01:17`
- `15:36:18`

Example outputs of 24-hour clock without seconds:

- `13:13`
- `10:42`
- `15:44`
- `14:55`
- `10:48`

Example outputs of 12-hour clock with seconds:

- `9:03:23 p.m.`
- `5:13:10 a.m.`
- `12:47:11 a.m.`
- `10:12:26 p.m.`
- `2:30:57 a.m.`

Example outputs of 12-hour clock without seconds:

- `6:16 p.m.`
- `8:55 a.m.`
- `10:11 a.m.`
- `11:47 p.m.`
- `8:08 p.m.`

### Random date and time (ISO 8601)
Generates a date and time in the ISO 8601 standard format.

The minimum and maximum years can be set using the ['Earliest possible year'](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#earliest-possible-year) and ['Latest possible year' settings](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#latest-possible-year).

Whether or not to include timezone indicators, and what format they use, can be selected using the ['Timezone format' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#timezone-format).

Example outputs with random offset timezone indicators:

- `2025-03-17T03:25:37-03:30`
- `2029-02-09T07:47:33-05:00`
- `1980-11-06T06:34:52+11:00`
- `1911-11-08T01:56:01+12:45`
- `2062-05-31T12:54:50-08:00`

Example outputs with UTC timezone indicators:

- `2076-07-21T18:42:20Z`
- `2084-08-12T21:00:30Z`
- `2000-02-03T04:40:34Z`
- `1933-03-09T18:41:36Z`
- `2069-03-22T13:34:07Z`

Example outputs with no timezone indicators:

- `2060-05-20T16:44:23`
- `1928-12-08T20:12:48`
- `2026-03-16T09:54:00`
- `1998-05-10T15:52:07`
- `1945-01-27T20:29:26`

## Colors

### Random hexadecimal color
Generates a random hexadecimal color code.

Whether the color code is formatted in uppercase or lowercase can be set using the ['Capitalize generated hex colors' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#capitalize-generated-hex-colors).

Example outputs:

- `#c81787`
- `#1fb47b`
- `#7cebd1`
- `#78ca3b`
- `#803630` 

### Random RGB color
Generates a random color in the sRGB color space as a comma-separated set of values.

RGB colors can be automatically generated in a CSS compatible format by enabling the ['Output colors in CSS compatible formats' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#output-colors-in-css-compatible-formats).

Example outputs: 

- `20, 193, 125`
- `222, 85, 52`
- `201, 49, 17`
- `18, 103, 202`
- `64, 67, 61`

Example outputs with CSS compatible formats enabled:

- `rgb(36, 10, 57)`
- `rgb(190, 1, 81)`
- `rgb(10, 50, 211)`
- `rgb(161, 71, 20)`
- `rgb(244, 119, 46)`

### Random HSL color
Generates a random color in the HSL color space as a comma-separated set of values.

HSL colors can be automatically generated in a CSS compatible format by enabling the ['Output colors in CSS compatible formats' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#output-colors-in-css-compatible-formats).

Example outputs: 

- `126, 86, 54`
- `57, 61, 89`
- `332, 92, 24`
- `199, 83, 99`
- `220, 57, 63`

Example outputs with CSS compatible formats enabled:

- `hsl(347, 73%, 99%)`
- `hsl(19, 68%, 19%)`
- `hsl(89, 50%, 20%)`
- `hsl(169, 93%, 30%)`
- `hsl(258, 19%, 70%)`

## Countries

> **Note:** Despite the names of these generators, the list of possible outputs contains all options that are part of ISO 3166-1, which includes both independent countries and non-independent territories. For example, Puerto Rico is listed separately from the United States. 

### Random country name
Selects a random country name from an internal list of countries.

Example outputs: 

- `Luxembourg`
- `Papua New Guinea`
- `Tanzania, United Republic of`
- `Malta`
- `Mongolia`

### Random country code (ISO 3166 alpha-2)
Selects a random ISO 3166 alpha-2 country code from an internal list of countries.

Example outputs: 

- `NL`
- `MF`
- `IL`
- `HM`
- `TH`

### Random country code (ISO 3166 alpha-3)
Selects a random ISO 3166 alpha-3 country code from an internal list of countries.

Example outputs: 

- `BHR`
- `CHE`
- `SRB`
- `COK`
- `COG`

### Random country code (ISO 3166 numeric)
Selects a random ISO 3166 numeric country code from an internal list of countries.

Example outputs: 

- `498`
- `262`
- `372`
- `688`
- `646`

## Names

### Random full name
Selects a random first and last name from an internal list of human names.

Example outputs: 

- `Lindsey Grabowski`
- `Herta Desai`
- `Elease Vaz`
- `Debera Warsamé`
- `Dwight Rego`

### Random first name
Selects a random first (or given) name from an internal list of human names.

Example outputs: 

- `Berenice`
- `Maribeth`
- `Bebe`
- `Chris`
- `Yasuko`

### Random last name
Selects a random last (or family) name from an internal list of human names.

Example outputs: 

- `Sabriye`
- `Gallárdi`
- `Castelo Branco`
- `da Mata`
- `Perko`

## Web

### Random domain name
Generates a random domain name using Lorem Ipsum text.

The list of domain extensions (or TLDs) used when generating can be configured using the ['Possible domain extensions' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#possible-domain-extensions).

Example outputs: 

- `proidentvoluptateea.org`
- `magnadolore.org`
- `aliquaesse.net`
- `cupidatatestdolore.com`
- `proident.com`

### Random web address
Generates a random web address, including a protocol, an (optional) subdomain, domain name, file path, query string, and hash, for covering every conceivable base.

The list of domain extensions (or TLDs) used when generating can be configured using the ['Possible domain extensions' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#possible-domain-extensions).

Example outputs: 

- `https://dolorexcepteur.net/esse/lorem?non=nulla&ea=6135#nostrud`
- `https://amet.loremdodeserunt.org/nostrud/deserunt?reprehenderit=duis&aute=4784#amet`
- `http://veniam.veniamenimadipisicing.com/ea/mollit?ea=sit&nisi=6290#et`
- `http://www.nostrudofficia.com/dolore/labore?nostrud=est&non=5866#reprehenderit`
- `https://www.sint.com/ex/ex?reprehenderit=adipisicing&ad=9767#culpa`

### Random email address
Generates a random email address using Lorem Ipsum text.

The list of domain extensions (or TLDs) used when generating can be configured using the ['Possible domain extensions' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#possible-domain-extensions). Alternatively, enabling the ['Use real email domains' setting](https://github.com/querkmachine/nova-randomize-everything/wiki/Settings#use-real-email-domains) will generate email addresses using the domains of real email providers.

Example outputs: 

- `chingmez29@veniam.net`
- `shirelynulla@officiaaliquip.org`
- `irureosvit@laboreamet.net`
- `kaila_58@ad.net`
- `nostrud_ex25@cillumipsumirure.net`

Example outputs with real email domains enabled:

- `ad_weber@googlemail.com`
- `eulah.ea@protonmail.com`
- `keila.pires59@yahoo.com`
- `dee.alagi88@outlook.com`
- `miguelina_duis54@gmail.com`
