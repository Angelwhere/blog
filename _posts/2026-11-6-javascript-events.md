# ONNJELS BLOG 

### JavaScript Events <3 

# Introduction

#### Dear diary blog, im back again, except this time im talking about coding. For my second blog post, I decided to focus on JavaScript event listeners, specifically the addEventListener() method and some of the events that come with it. At first, JavaScript can seem like a lot of remembering different methods and figuring out what everything does, but event listeners are actually pretty interesting(and easy) once you understand them.An event listener basically allows a website to respond to something a user does. Whether that’s clicking a button, pressing a key, releasing a key, or moving a mouse over something, JavaScript can detect those actions and respond accordingly. Event listeners are usually used to make websites interactive instead of having everything just sit there looking pretty.I chose this topic because I wanted to understand how websites actually respond to people using them, and its the easiest thing to me. I especially wanted to learn more about keyboard events like keydown and keyup, because there are more ways to interact with a website than just clicking everything.

# Click!
#### Lets start with something simple: clicking a button. The click event is probably one of the easiest events to understand because we've all used buttons on websites before

![click](/blog/images/click.jpeg "Button click")

#### So whats actually happening here? First, JavaScript finds the button and paragraph using document.getElementById(). Then, addEventListener() tells the browser to wait until somebody clicks the button. Once that happens, the function runs and changes the paragraphs text using textContent.

# Output:

#### Before clicking, nothing appears underneath the button.

#### After clicking:

## “You clicked the button!”

#### Pretty simple, right? The reason this works is because JavaScript is listening for the click event. Once it detects the action, it runs the function and updates the webpage.

# Keyboard Events: Keydown & Keyup
#### Now this is where things get a little more interesting. Did you know JavaScript can detect when you press and release a keyboard key? That’s where keydown and keyup come in.

### The difference is actually pretty straightforward:

1. keydown happens when you press a key.
2. keyup happens when you release a key.

![keyboard](/blog/images/keyboard.jpeg "Keyboard up/down")

#### Lets break this down. First, JavaScript finds the input box. Then we add two separate event listeners. One listens for when a key is pressed, while the other listens for when that same key is released.

#### You might also notice event.key. I was told this tells JavaScript which key the user interacted with. The console.log() statements display that information in the browsers developer console.

# Output:

#### If I press and release the letter A, the console displays:

### Key pressed: a

 ### Key released: a

#### The reason the messages appear in this order is because pressing the key triggers keydown first. Releasing it triggers keyup afterward. Its a small detail, but understanding the difference matters when you're creating something that needs to respond to keyboard actions.

# Mouseover & Mouseout
#### Okay, so we’ve covered clicking and keyboard events. What about the mouse itself?

#### The mouseover event happens when someone moves their mouse over an element. Theres also mouseout, which happens when the mouse moves away from that element.

#### For example, imagine a heading that changes color whenever you hover over it.


![mouse](/blog/images/keyboard.jpeg "Mouseover/out")

### First, we locate the heading using its ID. The mouseover event changes the text color to blue when the mouse moves over it. Then, when the mouse leaves, mouseout changes the color back to black.

# Output:

1. Before hovering: The heading is black.

2. While hovering: The heading turns blue.

3. After moving the mouse away: The heading turns black again.

#### This works because each event has its own function. JavaScript detects where the mouse is and changes the styling depending on the action. Its a simple way to make a webpage feel more interactive without writing a ton of code.

# Mistakes Happen!
#### Of course, coding wouldn’t be coding without a few mistakes along the way which i make a lot. One common mistake when using event listeners is forgetting that JavaScript is case-sensitive. (This has happened to me a lot)

![mistake](/blog/images/mistake.jpeg "Common mistake")

#### At first glance, this might look completely fine. However, there’s one small problem: the C in "Click" is capitalized.

#### JavaScript expects the event name to be written as "click" in lowercase. Since the spelling and capitalization matter, the browser won’t recognize "Click" as the needed click event.

### Then fix! 

#### And just like that, the problem is fixed. It’s a small mistake, but it shows why paying attention to details is important when coding.

# Signing Off <3
#### Overall, learning about event listeners helped me understand how JavaScript makes websites respond to actual people. Before learning about them, I knew websites could react to clicks and keyboard actions, but I didn’t really think about how those interactions were programmed obviously.

#### Now I understand how addEventListener() works and how events like click, keydown, keyup, mouseover, and mouseout can each trigger different functions. I also learned that even small mistakes, like incorrect capitalization, can stop code from working the way it’s supposed to.

#### I can definitely see myself using these concepts in future projects, especially when creating interactive websites, forms, or even simple games. There’s still a lot more JavaScript for me to learn, but understanding how to make a website respond to its users is a pretty good place to start.

## This is Onnjel Pitter signing off!