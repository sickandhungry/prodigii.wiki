# Prodigii - Ideas

## Purpose

Prodigii is a web application for comparing lyrics in different songs.

I got the idea by thinking about how different the lyrics are in Chance the Rapper's earlier albums and his new album. How have the keywords changed? What has stayed the same?

## Data

The app will be initially populated with Chance lyrics, but any songs can be added. 

A JSON document holds song title, album title, artist name, and link to a text file with lyrics scraped from Genius (thanks to [djanatyn](https://github.com/djanatyn) for scraping).

## Layout

After header and navbar, user will be presented with two text input boxes. As the user types, they will be presented with a predictive dropdown of songs in the database. After choosing a song, the album and year (album art?) will be listed under the input boxes.

There will be a compare button centered under the input boxes. After choosing two songs from the dropdown, the user will click the compare button to generate the diagram.

Under the compare button will be the diagram. Rather than generating a Venn Diagram, we will use a pre-made image as a background for the data. After the user chooses two songs, the Venn Diagram will be populated with words from the song.

Commonly used words (a, the, etc.) will be left out. Words will be sized based on their frequency in the song. Words will be colored (lighter or darker versions of the background color) based on their length or frequency in the English language. As users hover over words, a small popup will appear to show the number of times the word was used.

The complete song lyrics will appear beneath the diagram. If somebody clicks a word in the diagram, the lines that word appears in will become highlighted. 

The entirety of the page (besides navbar and compare button) will be split in half based on the two input boxes:

SONG 1 INPUT BOX---------------------------SONG 2 INPUT BOX

SONG 1 ALBUM, YEAR-----------------------SONG 2 ALBUM, YEAR

SONG 1 CIRCLE-----------INTERSECTION----------SONG 2 CIRCLE

SONG 1 LYRICS-----------------------------------SONG 2 LYRICS