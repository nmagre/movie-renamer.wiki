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
This expression have 3 part ` (` , tag `<y>` and `)` and remember

> if the first **tag** or **expression** encountered return nothing then nothing is returned



