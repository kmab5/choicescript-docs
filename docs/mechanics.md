# Part 5: Advanced Mechanics

Once you have mastered branching text, you can start building actual game systems. This requires math, data structures, and the ability to reuse code.

## 10. Math and Numbers

ChoiceScript handles basic arithmetic like most calculators, but it also includes a unique system called "FairMath" designed specifically for percentage-based RPG stats.

### Basic Arithmetic

You can perform standard math operations inside `*set` or `*if` commands.

-   `+` (Add)
-   `-` (Subtract)
-   `*` (Multiply)
-   `/` (Divide)
-   `modulo` (Remainder division)

**Syntax:** `*set variable [operator] number`

```choicescript
*set gold + 10
*set gold - 5
*set damage (strength * 2)
*set arrows / 2
```

_Note: ChoiceScript does not support decimals (floats). Numbers are rounded down to the nearest integer._

### FairMath (`%+` and `%-`)

This is a feature unique to ChoiceScript. It is used to keep stats between 0 and 100 without ever crossing those boundaries. It also applies "diminishing returns."

-   **`%+` (Fair Add):** The higher the stat, the harder it is to raise it.
    -   If you have 10% Strength and add `%+ 20`, you gain a lot.
    -   If you have 90% Strength and add `%+ 20`, you gain very little.
-   **`%-` (Fair Subtract):** The lower the stat, the harder it is to lower it further.

**Why use it?** It prevents a stat from ever going above 100 or below 0, which breaks game balance.

```choicescript
*set strength %+ 20
*set strength %- 10
```

### Randomization (`*rand`)

To generate a random number (for dice rolls or damage variance), use the `*rand` command.

**Syntax:** `*rand variable_name min_number max_number`

```choicescript
*temp die_roll
*rand die_roll 1 6

You rolled a ${die_roll}.
*if die_roll = 6
    Critical Hit!
```

---

## 11. Subroutines and Scene Management

As your game grows, you will find yourself typing the same code over and over (e.g., a combat calculation or a "Check Inventory" script). Subroutines allow you to write code once and run it from anywhere.

### Local Subroutines (`*gosub` and `*return`)

This jumps to a specific label, runs the code, and then **returns** to exactly where it left off.

```choicescript
You encounter a goblin.
*gosub calculate_damage
You hit the goblin for ${damage} damage.
*finish

*label calculate_damage
*if sword_equipped
    *set damage 10
*else
    *set damage 2
*return
```

### Global Subroutines (`*gosub_scene`)

This works like `*gosub`, but it can pull code from a completely different file. This is perfect for complex systems stored in a dedicated file (e.g., `mechanics.txt`).

**Syntax:** `*gosub_scene [filename] [label]`

```choicescript
*gosub_scene combat_system attack_check
```

### Moving Between Scenes (`*goto_scene`)

Unlike `*finish` (which goes to the _next_ scene in your list), `*goto_scene` jumps to a specific file immediately. This is one-way; it does not return.

**Syntax:** `*goto_scene [filename] [optional_label]`

```choicescript
*goto_scene chapter_two
*goto_scene chapter_three dungeon_entrance
```

### Parameters (Arguments)

You can pass data into a subroutine.

1.  Use `*params` at the start of your subroutine label.
2.  Pass arguments when calling the `*gosub`.

```choicescript
*gosub heal_player 50

...

*label heal_player
*params amount
*set health + amount
You were healed for ${amount} points.
*return
```

---

## 12. String Manipulation and Arrays

ChoiceScript is a text engine, so manipulating text is a core strength.

### Concatenation (`&`)

You can join two pieces of text (strings) together using the ampersand `&`.

```choicescript
*create first_name "John"
*create last_name "Doe"
*create full_name ""

*set full_name first_name & (" " & last_name)
```

_Output of `${full_name}`: "John Doe"_

### Simulated Arrays (The Bracket Syntax)

ChoiceScript does not have "true" arrays (lists) like JavaScript or Python. Instead, it simulates them using variable names ending in numbers and bracket notation.

To create a list of items, you manually create variables: `item_1`, `item_2`, `item_3`.

You can then access them using a counter variable inside brackets `[]`.

```choicescript
*create item_1 "Potion"
*create item_2 "Sword"
*create item_3 "Shield"
*create current_slot 2

You pull out your ${item[current_slot]}.
```

_Output: You pull out your Sword._
_(Because `current_slot` is 2, the game looks for `item_2`.)_

### Player Input

To let the player type their own name or enter a number.

-   **`*input_text`**: Opens a text box.
-   **`*input_number`**: Opens a number-only box.

```choicescript
"What is your name?" asks the guard.
*input_text name

"How much gold do you wager?"
*input_number bet_amount 1 gold
```

_Note: The arguments for input_number are `variable`, `min`, `max`._

---

## 13. Images and Sound

While ChoiceScript is text-based, you can enhance the atmosphere with media.

### Images (`*image`)

You can display images inline with the text.

-   **Location:** Images must be in your `mygame` folder (usually alongside `index.html` or in a specific `images` folder, depending on your build setup).
-   **Syntax:** `*image [filename] [alignment]`

```choicescript
You arrive at the castle.
*image castle.jpg center
```

_Alignment options: `left`, `right`, `center`, `none`._

### Sound (`*sound`)

You can play background music or sound effects.
**Warning:** Modern browsers often block audio from auto-playing. Do not rely on sound for critical game cues.

```choicescript
*sound explosion.mp3
```
