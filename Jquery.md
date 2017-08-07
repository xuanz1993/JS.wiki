1. How to interact with DOM with Jquery
* '$' 
* .css('', '')
* .text()
* .html()
* .eq(1).attr('type','checkbox')
* .eq(0).value('new value')
* .addClass('turnRed)
* .reMoveClass()
* .toggleClass('turnBlue')
2. Event
* click `$('h1').click(function(){$(this).text('I was changed!')})`
* keypress
```
$('input').eq(0).keypress(function(){$('h3'.toggleClass('turnBlue'))})
```
* .on() == eventListener
* event animation

