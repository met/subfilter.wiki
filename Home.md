# Subfilter for Netflix wiki!

## How to use Subfilter 

1. Install Subfilter for your browser (Chrome or Firefox)
2. Open Netflix movie
3. Switch off Netflix subtitles (the button down on the interface)
4. Select subtitles language and subtitles filter (up on the interface)

![Screenshot of Subfilter User interface](https://github.com/met/subfilter/raw/master/img/subfilter-ui.png)

## Filters - how it works

General filters in this extension works in simple way. They keep words at beginning of subtitle text and delete words at the end. How many words are deleted depends whether you choose difficult or easy filter.
In future there may be more filters with different logic. Some of them may be even language specific.
You can even write you custom filters. 😀

## Custom filters

Yes, you can write your custom filters. In custom filters you specify what exactly happens with subtitles before they are displays. You need to know JavaScript programming to do this.

For now you can do this only in extension version that is downloaded directly from GitHub here. You need to edit file `custom_filters.js` and write your filter there. In future there could be some user inteface for this, to make is easier.