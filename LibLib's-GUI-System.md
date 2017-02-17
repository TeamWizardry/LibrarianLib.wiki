# GUIs

The Gui System works by components. Specifically `GuiComponent`s. These are like modules that you throw together, each module does something, renders something, clicks something, listens to events and responds, etc... all within itself.

The system follows a base structure: Components have component children or parents. A custom `button` component could have a child component that renders the `button`'s texture, another child that renders the "`CLICK HERE`" text, and another child that renders and item on top of it. You can hook a `MouseClickEvent` to the main parent `button` component and it'll do all the work for you so long as the bounding box of the `button` holds all the children inside of it. You can set the `button` component to be invisible and all the children will follow and vice versa. It's all ridiculously modular and stupid flexible.

Let's get started.

# GuiBase

So to make a gui that uses the component system, you extend the class `GuiBase` and register it like any vanilla gui.

Make the constructor of the class and implement `super(<GUI_WIDTH>, <GUI_HEIGHT);` in your constructor. This will obviously set the gui's size; it will auto resize with the window, it will auto center itself, and it'll do all the gridy internals for you. You now literally have a complete gui.

You can override vanilla methods like doesGuiPauseGame to customize your gui and stuff obviously since GuiBase extends the vanilla gui.

# Components

LibrarianLib provides you with tons of pre-made components to do whatever the fuck you want, so we're going to use those. If you need a specific component, you can do that. But we'll get to that later. For now, take a look at the list of components here: https://github.com/TeamWizardry/LibrarianLib/tree/master/src/main/java/com/teamwizardry/librarianlib/client/gui/components

Some of the components are incomplete or discontinued like 3DView.

You make all of your components in `your constructor`, you need nothing else but `the constructor`. 

So what you do is you make a new instance of the component you desire in `your constructor` and add it to the gui via `getMainComponents.add(<COMPONENT>);` like so:

```java
		ComponentSprite componentBackground = new ComponentSprite(background, 0, 0);
		getMainComponents().add(componentBackground);
```

ComoponentSprite renders images into the gui via LibLib's Sprite system. You can read up on the Sprite system [here](COMING SOON).

In this case, I wanted to add a background image to my gui that renders my book texture. The book's sprite's field is called "background" in this case, and I positioned the book at "0,0". In our case, because liblib is so powerful and amazing and beautiful and awesome, it CENTERS the book in the middle of the screen. The system works by offsetting from the center of the screen rather than vanilla's shitty top left corner thing.

With these 2 lines alone with the constructor, we end up with this: ![](http://i.imgur.com/TB8ik9w.png)

And this is our entire class:

```java
public class BookGui extends GuiBase {

	public static Texture SPRITE_SHEET = new Texture(new ResourceLocation(Wizardry.MODID, "textures/gui/book/book.png"));
	private static Sprite background = SPRITE_SHEET.getSprite("background", 145, 179);

	public BookGui() {
		super(145, 179);
		ComponentSprite componentBackground = new ComponentSprite(background, 0, 0);
		getMainComponents().add(componentBackground);
	}
}
```

The 2 fields get the sprite, which aren't that important for this documentation.

# Children & Event hooking

Let's make a trade gui with slots each containing a "buy" button, a price with text, a coin icon, and items representing the output:
![](http://i.imgur.com/zgVOYeh.png)

Ok that's admittedly a lot of components, but I made a TradeSlot class for each "slot" in the gui that we will be checking out:

![](http://i.imgur.com/caTTC8f.png)

First off, I made a `ComponentVoid` which is just an empty component of pure nothingness. It's used like a plate to stuff components into mainly. Each tradeslot in my gui is a `ComponentVoid` by itself.

```java
		ComponentVoid plate = new ComponentVoid(0, 0, 64, 24);
```
The bounding box is 64, 24 and I positioned it at 0, 0 because it doesn't matter in this case because I reposition the list of tradeslots with another component after.

Next: The buy button.
[This is a gif of the buy button when hovered over.](http://i.imgur.com/KrDw8QP.gifv)

The buy button lights up with another texture when hovered over. This is done like so:

```java
		ComponentSprite buyButton = new ComponentSprite(sprBuyNormal, 40, 0);
		
		buyButton.BUS.hook(GuiComponent.ComponentTickEvent.class, (event) -> {
			IWalletCapability walletCap = Minecraft.getMinecraft().player.getCapability(CapabilityWallet.WALLET, null);
			if (tradeInfo.cost <= walletCap.getAmount()) {
				if (event.getComponent().getMouseOver())
					buyButton.setSprite(sprBuyHighlighted);
				else buyButton.setSprite(sprBuyNormal);
			} else buyButton.setSprite(sprBuyLocked);
		});
```
So I made a `ComponentSprite` for the regular buy button texture (which is called sprBuyNormal) and positioned it at (40, 0). One very very important detail to know is that the position of a child component is **RELATIVE** to it's parent. So (0,0) of the buy button would be the **TOP LEFT** corner of the `ComponentVoid` which will be the parent of this thing.

Next, to make the button light up when hovered over, we hooked a ComponentTickEvent. A thing to note here: I could've used the events `MouseIn/MouseOut` events but I didn't because I was lazy and didn't want to hook 2 events, but you can and *should* do that instead.

The `ComponentTickEvent` fires every tick obviously. In it, I check if the player is able to afford the amount, if so, replace the texture of buyButtom with a highlighted version if the mouse is hovering it in `getMouseOver()`