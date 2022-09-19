**Note**: This guide is for integration to the website [SmiteBuildMaker](https://smitebuildmaker.kirbout.repl.co/). Because its main repository is private, this guide is instead hosted here. This is _not_ relevant to the Smite-API-Application.

## What kind of integration?

This isn't an embed or an API. It's a link that you can create to lead users to this site to display and calculate builds you reference on your own.

**Example**: Let's say you have a website which displays the most relevant builds in the recent week. Each of these builds _may_ potentially be automatically generated, and with those generations could include a step for creating a link to SmiteBuildMaker. This link will load with its associated build preloaded, so users can view its states immediately -- without you having to do the calculations, or them having to build it themselves.

## How does it work?

The link sharing is done using a unique aspect of hyperlinks. In short, information may be placed after a link proceeding a `?` symbol, like this:

`www.website.com/?var=value`

This allows you to sent information that the website may interpret. SmiteBuildMaker uses this function to store builds in a link. Example:

`https://SmiteBuildMaker.kirbout.repl.co/?Lg=1864&Ll=20&Li0=19587&Li1=7904&Li2=21483&Li3=14085&Li4=14096&Li5=12664&Lb=none&Lfb=none&Leb=none&Lpb=none&Rg=2110&Rl=20&Ri0=19512&Ri1=7537&Ri2=12664&Ri3=14096&Ri4=9364&Ri5=14850&Rb=none&Rfb=none&Reb=none&Rpb=none&bn=false`

While this is a full link for sharing, most website will only display one build. In this case, you can remove any parameter labeled with an "R", as well as the final parameter, "bn".

`https://SmiteBuildMaker.kirbout.repl.co/?Lg=1864&Ll=20&Li0=19587&Li1=7904&Li2=21483&Li3=14085&Li4=14096&Li5=12664&Lb=none&Lfb=none&Leb=none&Lpb=none`

This link will give you the same result as the last _without_ the right-side God.

## Parameters

**Important Notes**: <br>
   - "L" may be replaced with "R" if you would like the build to appear on the _right side_.<br>
   - Each buff parameter MUST have a value to avoid visual complications.<br>
   - The calculations will not work without a selected God.<br>

**Base Link**: `https://SmiteBuildMaker.kirbout.repl.co/?`<br>

**God**: `Lg=1864`<br>
   - Value MUST be a God ID _OR_ "N" for none.<br>

**Items 1 - 6**: `Ll=20&Li0=19587&Li1=7904&Li2=21483&Li3=14085&Li4=14096&Li5=12664`<br>
   - Values MUST be item IDs _OR_ "N" for none.<br>

**Buff**: `Lb=none`
   - Valid Buff Values: Speed_Buff, Power_Buff, Void_Buff, Health_Buff, Mana_Buff<br>
   - Valid Enhanced Buff Values: Enhanced_Speed_Buff, Enhanced_Power_Buff, Enhanced_Void_Buff, Enhanced_Health_Buff, Enhanced_Mana_Buff, none<br>

**Fire Giant Buff**: `Lfb=none`<br>
   - Valid Fire Giant Buffs: Fire_Giant, Enhanced_Fire_Giant, none<br>

**Elixir Buff**: `Leb=none`<br>
   - Valid Elixir Values: Power_Elixir, Defense_Elixir, none<br>

**Potion Buff**: `Lpb=none`<br>
   - Valid Potions: Power_Poition, none<br>

**Item Numbers**: `bn=true`<br>
   - Valid Values: true _OR_ false<br>
   - Displays builds with numbers showing their order




