# Subfilter for Netflix wiki!

## How to use Subfilter 

1. Install Subfilter for your browser (Chrome or Firefox)
2. Open Netflix movie
3. Switch off Netflix subtitles (the button down on the interface)
4. Select subtitles language and subtitles filter (up on the interface)

![Screenshot of Subfilter User interface](https://github.com/met/subfilter/raw/master/img/subfilter-ui.png)

## What movies to choose?

I recommend practicing with series instead of movies. Because language skills need repeating. There is better to watch one short episode several times a week than only one large movie once.

For best experience search for movies with original audio and subtitles in your target language. Because when movies get translated, there are often differences between audio content and subtitles text. Meaning is the same, but words are a little bit different. These difference can make practising with Subfilter hard or even impossible. Try to watch first episode of a serie and if there are many differences between audio and subtitles that stress you, better try another serie.

## Enable more languages on Netflix

Some movies have only one language and others have more of them. Usually movies produced by Netflix itself contain many languages. But by default Netflix shows you only some of them. You can select which languages you prefere on Netflix profile page.

Go on your Netflix profile page https://www.netflix.com/YourAccount , scroll down to *Profile & Parental controls*, select your profile and choose *Language - change*.

If this doesn't work, you can download extension [Language Learning with Netflix](https://languagelearningwithnetflix.com/) that will unlock all available languages.

The best practice is to keep only one extension for Netlix switched on and switch off the others. Because these browser extensions can interfere with each other. But until now Subfilter for Netflix and Language Learning with Netflix works pretty well together.

## Filters - how it works

General filters in this extension works in simple way. They keep words at beginning of subtitle text and delete words at the end. How many words are deleted depends whether you choose difficult or easy filter.
In future there may be more filters with different logic. Some of them may be even language specific.
You can even write you custom filters. 😀

## Custom filters

Yes, you can write your custom filters. In custom filters you specify what exactly happens with subtitles before they are displays. You need to know JavaScript programming to do this.

For now you can do this only in extension version that is downloaded directly from GitHub here. You need to edit file `custom_filters.js` and write your filter there. In future there could be some user inteface for this, to make is easier.
