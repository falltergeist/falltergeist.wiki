MainMenu starts playing 07desert.acm as background music. It's not reset on transition to credits/options/etc., but reset on transition back to MainMenu.

It is safe to assume, that original game never stops music. Only when it starts another (or movie, or speech).
And that MainMenu always calls playMusic(07desert) on activation (and fadeIn)

TODO: test, if speech actually stops music. Maybe they are played together.

Feel free to add action->sound mappings below:

    | Action                   | Sound     |
    | Main menu button press   | nmselec0  |
    | Main menu button release | nmselec1  |


