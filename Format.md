Renaming use a custom format with **tags** and **expression**.  
All **tags** and **expression** begins with `<` and end with `>`  
**Tags** are predefined E.g : `<t>` is the title.  
**Expression** are unknown **tags** or either anything enclosed in `<...>` E.g : `<Mytag>` or `<<t> HD>`  

## Movie Tag

There are two kind of **tag**, "simple" **tag** with on value and multiple values **tag**  
For example title `<t>` is a "simple" **tag** it only have a single value but genre `<g>` can have more than one value.  

Multiple values **tag** can be selected one by one with the following syntax : `<Xn>` where “X” is the tag and “n” the number  

If you want the third genre : `<g3>`  
Nothing is return if there is no third genre.
If you don't specify a number return depends on settings, by default only the third first values are return and separated by `, `

E.g : `<g>`
```
Action, thriller, drama
```

### Tag

Tag | Description | Example
------------ | ------------- | -------------
`<t>` | Title | The Shawshank Redemption
`<ot>` | Original title | The Shawshank Redemption
`<st>` | Short title (without article "The" if title begins with it) | Shawshank Redemption
`<tp>` | Title prefix (article) | The
`<fn>` | File name (without extension) | Les Évadés (1994)
`<y>` | Year | 1994
`<rt>` | Runtime/duration in minute | 142
`<ra>` | Rating note | 9.3
`<mpaa>` | Mpaa rating | R
`<time>` | Current time (format can be changed in settings) | 10h08min
`<tt>` or `<imdb>` | Imdb id | tt0111161
`<tmdb>` | The movie database id | 278
`<allo>` | Allocine (and website from the same group) id | 11736
`<kino>` | Kinopoisk id | 326
`<rotten>` | Rotten tomatoes id | 12989

### Tag multiple values

Tag | Description | Example
------------ | ------------- | -------------
`<g>` | Genre | Crime, Drama
`<d>` | Director | Frank Darabont
`<a>` | Actor | Tim Robbins, Morgan Freeman, Bob Gunton
`<c>` | Country | USA

### Tag mediainfo (optional)

You can have more **tags** if you install [mediainfo](https://mediaarea.net/en/MediaInfo) library

Tag | Description | Example
------------ | ------------- | -------------
`<vc>` | Video codec | x264
`<vh>` | Video height | 720
`<vw>` | Video width | 1280
`<var>` | Video aspect ration | 1.778
`<vr>` | Video resolution | 1280x720
`<vd>` | Video definition (SD or HD) | HD
`<vrt>` | Video runtime (in millisecond) | 8536834
`<vfc>` | Video frame count (number of frame) | 204884
`<vfr>` | Video frame rate | 24.0
`<vst>` | Video scan type | Progressive
`<vcf>` | Video container format | Matroska


Tag multiple values | Description | Example
------------ | ------------- | -------------
`<ac>` | Audio codec | DTS, DTS
`<ach>` | Audio channel | 5.1, 5.1
`<al>` | Audio language | fr, en
`<att>` | Audio title | FRENCH DTS 51  1536 Kbps, ENGLISH DTS 51  1536 Kbps
`<ab>` | Audio bitrate | 1509000, 1509000
`<abm>` | Audio bitrate mode | CBR, CBR
`<stt>` | Subtitle title | Français
`<stl>` | Subtitle language | fr

### Tag option

There are some option that you can use on a **tag** with the following syntax `<X:options>`, delimiter for option is `:` and you can add one or more option after it.  

for example I want title `<t>` in UPPERCASE and only with words character

```
<t:uw>
```
Option | Description | Example
------------ | ------------- | -------------
`i` | Ignore case, value will be return as is |
`u` | UPPERCASE | THE SHAWSHANK REDEMPTION
`l` | lowercase | the shawshank redemption
`f` | First letter uppercase | The shawshank redemption
`w` | Keep only word character
`d` | Keep only digit character

Option is useful in many cases for example you want imdb id, with default settings you will have *Tt0111161* which is not nice, with option you can make it UPPERCASE `<tt:u>` *TT0111161* or lowercase `<tt:l>` *tt0111161* or even remove "tt" `<tt:d>` *0111161*

## Expression    

Default format for movies is `<t> (<y>)` 

```
The Matrix (1999).mkv
```
This is great, but what happens if there is no year `<y>` information ?

```
The Matrix ().mkv
```
Your file will look ugly which is why **expression** exist.

**Expression** let you display or not information or you own text (or both), the rule is simple if the first **tag** or **expression** encountered return nothing (empty string) then nothing is returned  

Let's try to fix our precedent issue with format `<t>< (<y>)>`  
As you see `(<y>)` was enclosed with `<` and `>` and then it become an **expression** and then we've got :  

```
The Matrix.mkv
```
*Trailing space will be removed with default option so instead of `<t>< (<y>)>` you can use `<t> <(<y>)>`*

Our file look nice now due to `< (<y>)>` **expression**  
This expression have 3 parts ` (` , `<y>` and `)` and remember

> if the first **tag** or **expression** encountered return nothing then nothing is returned

So if tag `<y>` is not empty then ` (` and `) are return too, otherwise nothing is return.

## Compare

Sometimes you will want to display a **tag** or a string only if **tag** value is equal or not equals to *something*. To do that you can use `=` for equals and `!=` for not equals.  
**Compare** will compare all what is before `=` or `!=` and all what is after, so if you add other **tag** or text it will be included in comparison.
 
For example you want to display video height `<vh>` only if it is *1080*. 

```
<vh=1080>
```
For not equals to *1080* 

```
<vh!=1080>
```
The left part is return (`vh` **tag**), so if you want to have *1080* when it's not *1080* `<1080!=<vh>>` (yes this example has no sens) 

You can also make comparison in a "normal" way (preceding example is the shortest way) but you need to use an **expression** to do that

With the same example as before

```
<<vh>=1080>
```
This will return exactly the same thing.

Well, I'm happy but I want that for *720* and *1080*, How I can do ?  
You can do it like this `<vh=1080><vh=720>` but it's not really practical, which is why **compare** have an array feature.

### Array

An **array** start begins with pipe `|` and end with pipe `|` and values are separated by `,`.  
If there are something after the last pipe it will be removed and **array** works only on the right side.

Then `<vh=1080><vh=720>` become `<vh=|720,1080|>`, wow so nice but I want *720p* and *1080* and if I add a *p* after `=` if it's an *array* it will be removed and it's is a **tag** or a **string** it will be used in comparison.

You just need to use an **expression** `<<vh=|720,1080|>p>`

## Folder

You can create a folder with the **format**, you just need to add a `/` or `\` depending on your operating system.

E.g : 

```
<t>/<t> (<y>)
<t>\<t> (<y>)
```
You can have multiple folder and named as you like.  
Absolute and relative path works too.

E.g :

```
C:\\My Folder\<t> (<y>)
../../My Folder/<t> (<y>)
```

## Format example


Format | Result
------------ | ------------- 
`<t> (<y>)` | Avatar (2009)
`<t> (<rt>min) IMDB ID <tt:d> (<ra>)` | Jurassic Park (127min) IMDB ID 107290 (4.0)
`[<g1>] <t> (<ot>)` | [Action] Ip Man (葉問)
`<t>_[<d1>] (<a>) <vr> <vd:u>` | Pitch Black_[David Twohy] (Vin Diesel, Radha Mitchell, Cole Hauser) 1280X544 SD
`<t> (<y>) - <ot:u> [<vc>] {<att1>} {<att2>}` | Avatar (2009) - AVATAR [X264] {English Dts 1509Kbps} {French Dts 755Kbps}


