# Requirements

* Skyrim: Special Edition
* SKSE64 2.0.7+ http://skse.silverlock.org/
* SkyUI SE 5.2+ https://www.nexusmods.com/skyrimspecialedition/mods/12604
* RaceMenu SE 0.2.4+ https://www.nexusmods.com/skyrimspecialedition/mods/19080
* BodySlide 4.6.2+ https://www.nexusmods.com/skyrimspecialedition/mods/201
* SexLab Framework SE 1.63 Beta 2+ https://www.loverslab.com/topic/91861-sexlab-framework-se-163-beta-2-april-5-2018/
* UI Extensions 1.2.0+ https://www.nexusmods.com/skyrimspecialedition/mods/17561

# Changing Biological Functions / Genders

SGO uses a new system for attempting to assume your gender. When a character is first encountered it is inspected and we make some choices automatically to try and fit with how most of the people have communicated they are playing. This is a list of the choices it may make.

### Game says male, SexLab does not argue.
* Intent: Average Male.
* Result: The character will only produce semen.

### Game says female, SexLab does not argue.
* Intent: Average Female.
* Result: The character can produce gems and milk.

### Game says female, Sexlab says male.
* Intent: Magic Trap
* Result: The character can produce semen and milk.
* Note: Milk production without pregnancy is not done, they wont produce at this time.

### Game tells SGO you are a male, SexLab female.
* Intent: Magic Care Bear
* Result: The character can produce semen and gems.
* Note: Male bodies AFAIK don't have BodyMorphs so you won't get a belly bulge.

If you want something different, you can use the `[SGO] Main Menu` > `Actor Options` to make alterations to a character's biological functions. For example if you are one of those greedy people that want gems, milk, and semen, all in one.

# Known Issues