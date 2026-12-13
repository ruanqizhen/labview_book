# UI Design Examples

Even though numerous principles and standards for interface design have already been discussed, actual interface design remains highly adaptable, with multiple potential designs for a single functionality.

To explore various methods used in interface design, let's take designing the interface for a Reversi (Othello) game as an example, introducing specific techniques that can streamline the design process and enhance aesthetics. Reversi is chosen because it is engaging and features a relatively simple interface, making it an ideal teaching example. The game board consists of an 8x8 grid with pieces in two colors, black and white, placed within the squares. 

Creating such an interface can employ different approaches. Here, we'll demonstrate several methods, ranging from straightforward to more complex.

## Utilizing LabVIEW's Built-in Controls

The first step in interface design should always be to consider using or adapting existing controls. Leveraging built-in controls can significantly shorten development time. For this game, standard interface elements like buttons and text boxes can use LabVIEW's built-in controls. For the board and pieces, we can custom-build them using basic controls.

Consider the game pieces: the pieces are circular and only come in two colors, black and white, with a maximum of 64 pieces on the board. This makes LabVIEW's circular LED controls a suitable choice for representing the pieces:

![Circular LED Controls in LabVIEW](../../../../docs/images/image634.jpeg "Circular LED Controls in LabVIEW")

To make it look more like a real game piece, we can make some adjustments:
1. Increase its size.
2. Use the **Color tool** from the Tools Palette to set its *On* and *Off* colors to black and white, respectively.
3. Give it a meaningful label like `chess0` (we hide the label on the Front Panel, but use it in the Block Diagram code).

The enhanced appearance of the game piece is shown in the image below:

![Enhanced Appearance of the Game Piece](../../../../docs/images/image635.png "Enhanced Game Piece Appearance")

For Reversi, a total of 64 pieces are required, arranged in 8 rows by 8 columns. To create the additional pieces, copy and paste the first piece as a template. Selecting two pieces and copying them creates four; repeating this allows you to quickly generate 8, 16, 32, and finally 64 pieces:

![64 Game Pieces Required for the Game](../../../../docs/images/image636.png "64 Pieces Required for the Entire Game")

Next, arrange these pieces neatly using the **Align Objects**, **Distribute Objects**, and **Resize Objects** tools on the Front Panel toolbar. First, align the first row and column, adjust their spacing to be even, and then align the remaining pieces with them:

![Neatly Arranged 64 Game Pieces](../../../../docs/images/image637.png "64 Neatly Arranged Pieces")

With the Front Panel design finished, we move to the Block Diagram to handle the dynamic behavior of the pieces during gameplay.

## Implementing Code for Runtime Interface Changes

The 64 pieces are not always visible. At the start of the game, only four pieces are displayed, with subsequent moves adding more pieces. Each LabVIEW control has a **Visible** property that controls whether it is shown on the Front Panel. For board positions without a piece, the corresponding control can be hidden by setting its **Visible** property to `False`:

![Using a Control's Property Node to Hide the Control](../../../../docs/images/image638.jpeg "Setting Control Visibility with Property Node")

When designing interfaces, you often need to show or hide controls dynamically. Here are the most common strategies to achieve this:

- **Toggling Visibility**: You set the **Visible** property to `False` to hide the control and `True` to show it. This works well for a small number of controls. However, it can make editing the Front Panel difficult because hidden controls are invisible when the program is stopped, requiring you to find and show them manually before making changes. It also becomes cluttered if you try to overlap multiple controls in the same area.
- **Position Off-Screen**: You manipulate the control's **Position** property (coordinates) to move it outside the visible bounds of the Front Panel. For example, if the Front Panel window is 500x400, you can "hide" a control by moving it to coordinate (1000, 1000). To show it, you move it back. This ensures the controls are always visible on the Front Panel during edit mode (by scrolling) but hidden from the user at runtime.
- **Tab Control**: If you need to switch between groups of controls, place them on different pages of a Tab Control. You can then change the visible page programmatically. By setting the Tab Control's background and borders to transparent, you can create a seamless transition. This is the standard approach for building wizard-style (step-by-step) interfaces.

Returning to our Reversi game, opening the Block Diagram reveals a neatly organized array of 64 control terminals:

![Neatly Organized Control Terminals](../../../../docs/images/image639.png "Neatly Organized Control Terminals")

Manipulating 64 individual terminals manually would make the Block Diagram code bloated and difficult to maintain. To simplify the code, we can organize these 64 control references into an 8x8 two-dimensional array.

Instead of manually wiring 64 control references, we can build the array dynamically by fetching the controls by name. Since our controls are named systematically (`chess0` to `chess63`), we can loop through the names, obtain their references, and construct the 8x8 array:

![Obtaining References to All Controls](../../../../docs/images/image640.png "Obtaining References to All Controls")

The core of this code is "find a control reference by name", and it should be implemented with public API: take the front panel's `Controls[]` array of control references from the VI reference, loop over it reading each control's **Label.Text** property, and collect the references whose labels match. Wrap that logic in your own SubVI (call it `Get Control.vi` if you like) with the interface shown above.

Do not call undocumented internal VIs from the LabVIEW installation to do this: those files are implementation details of NI's internal tools, with no documentation and no compatibility promise, and an upgrade may rename them, change their interface, or remove them. Reading them for ideas is fine; depending on them is not. Also recognize that lookup by label is inherently fragile: renaming a label, duplicating a name, or moving a control into a container such as a tab control or cluster breaks or misdirects the search. It is justified only when controls are numerous and systematically named; with a handful of controls, creating explicit references and wiring them through is the robust approach.

The resulting `chess array` output is an 8x8 array of control references. During gameplay, updating a piece simply requires indexing this array to obtain the target control's reference.

In modular designs, you often need to pass multiple control references to a SubVI. A clean way to do this is to bundle the references into a cluster at startup and pass the cluster to the SubVI. This reduces the number of wires crossing the diagram.

However, a downside to this approach is that any layout change (adding or removing controls) requires updating the cluster definition, which propagates changes to all SubVIs using that cluster. To avoid this, you can pass only the main VI's reference to the SubVI, and fetch controls dynamically by name inside the SubVI using the public `Controls[]` traversal plus label comparison described above. The price is the fragility already noted — the label becomes the interface, so renaming a label is an interface change and must be managed as a team convention.

### Adding Decorations and Background Images

Once the pieces are configured, we need to add the chessboard grid. Since the board is static, we can build it using decorative elements. LabVIEW provides lines, boxes, and other shapes under the **Modern -> Decorations** palette:

![Decorations Control Palette](../../../../docs/images/image641.png "Decorations Control Palette")

Using these shapes, you can construct a chessboard grid. The image below shows a board built using black decorative lines:

![Using Decorative Lines on the Interface](../../../../docs/images/image642.png "Using Decorative Lines on the Interface")

Decorations are highly useful for grouping related controls visually or separating distinct sections of the UI.

If LabVIEW's built-in decorations are too simple, you can design a high-quality chessboard image in an external graphic editor and import it. You can copy the image and paste it directly onto the Front Panel, or drag and drop the image file onto the panel.

When imported, the image might sit on the top layer, obscuring the pieces. Use the **Reorder** tool on the toolbar and select **Move to Back** to place it behind the pieces. Once aligned, select the board and all the pieces, and select **Group** from the **Reorder** menu. This locks their relative positions so they can be moved together:

![Interface with Professionally Made Chessboard Background Image](../../../../docs/images/image643.png "Interface with Professionally Made Chessboard Background Image")

To achieve transparent backgrounds or drop shadows for irregular controls, use an image format that supports transparency — PNG first, since it supports per-pixel alpha; GIF supports a transparent color but has a limited palette and is rarely the right choice for new artwork. This concerns pasting or dragging an image onto the front panel; the formats accepted there are not identical to those the picture functions can read from file at runtime, as explained below, so do not conflate the two paths. The VI below shows two panels with custom drop shadows created using transparent PNGs:

![Adding Irregularly Shaped Images to the Interface](../../../../docs/images/image644.png "Adding Irregularly Shaped Images to the Interface")

If you want the background image to cover the entire window and scale automatically, you can set it as the pane background. Right-click the scrollbar of the Front Panel window, select **Properties**, and go to the **Background** tab to select an image (such as the "Clouds" theme shown below):

![Setting the VI Front Panel's Background Image](../../../../docs/images/image645.png "Setting the VI Front Panel's Background Image")

### Creating Custom User Controls

While the board looks professional, the pieces still look like industrial LEDs. We can create custom controls to give them a polished, physical look.

We can customize the circular LED by right-clicking it and selecting **Advanced -> Customize...** to open the Control Editor. We can remove the default glow effect and borders to make the piece look flat. Alternatively, in the VI, we can turn off the glow effect simply by unchecking **Visible Items -> Decal** in the control's right-click context menu:

![Removing the Light Effect from the Bulb Control](../../../../docs/images/image646.png "Removing the Light Effect from the Bulb Control")

For a premium look, you can import high-quality rendering files of game pieces (complete with realistic shadows and textures) directly into the Control Editor:

![Control More Closely Resembling a Real Chess Piece](../../../../docs/images/image647.png "Control More Closely Resembling a Real Chess Piece")

By configuring these custom controls as a [Strict Type Definition](data_custom_control#strict-type-definition) (.ctl), any future visual changes made to the `.ctl` file will automatically propagate to all 64 instances on your game interface.

### Refining the Interface Implementation

Let's evaluate this initial design by writing a brief initialization routine. At the start of the game, only four pieces (two black, two white) are placed at the center of the board:

![Programming Diagram for Placing 4 Chess Pieces](../../../../docs/images/image648.png "Programming Diagram for Placing 4 Chess Pieces")

Executing this code yields the following output:

![Interface Appearance After Running the Code](../../../../docs/images/image649.png "Interface Appearance After Running the Code")

Here, `Get All Chess.vi` parses the Front Panel to construct the 8x8 control reference array.

While this works, the implementation highlights several limitations:
1. Each board cell can have three states: *Empty*, *Black*, or *White*. However, the Boolean LED control only supports two states (*On* and *Off*). To represent three states, we are forced to combine the Boolean state with the control's **Visible** property, which requires maintaining two separate arrays in the code, complicating the logic.
2. Detecting which cell the user clicked is difficult. The Event Structure only returns the coordinates relative to the top-left of the Front Panel. If the chessboard moves, the coordinate calculation code breaks.

To resolve these issues, we can use a control that natively supports multiple states, such as a **Picture Ring** (located under **Classic -> Classic List & Ring -> Picture Ring**). We configure it with three values corresponding to three images:
- Value 0: Empty (transparent image)
- Value 1: Black piece
- Value 2: White piece

![Creating a Picture Ring Control](../../../../docs/images/image650.png "Creating a Picture Ring Control")

We use transparent PNGs for the pieces to preserve shadows. By using the **Color tool** to set the Picture Ring's borders and background to transparent, the control blends seamlessly into the board:

![Final Appearance](../../../../docs/images/image651.png "Final Appearance")

Even though the transparent cells look empty, they are active controls and can detect mouse clicks, returning the index of the clicked control directly.

However, placing 64 individual Picture Rings still clutters the Block Diagram. The most elegant solution is to place a single Picture Ring inside an **Array Control**, and expand the array to an 8x8 grid:

![Interface Appearance Using Arrays](../../../../docs/images/image652.jpeg "Interface Appearance Using Arrays")

We hide the array index display and set the array borders to transparent. Now, the entire chessboard is represented by a single, clean 2D array control. Initializing the board becomes a single write operation:

![Initializing the Array Type Chessboard Control, Code is Very Simple](../../../../docs/images/image653.png "Initializing the Array Type Chessboard Control, Code is Very Simple")

## Utilizing Drawing Controls

Some applications require custom graphics, plots, or dynamic drawings that cannot be built using standard controls. LabVIEW provides drawing controls for these requirements, primarily:
- **XY Graph** (for Cartesian plots)
- **3D Picture Control** (for 3D scene rendering)
- **2D Picture Control** (for freeform 2D graphics)

The **2D Picture Control** (located under **Programming -> Graphics & Sound -> Picture Functions**) is a blank canvas that allows you to draw shapes, text, and images programmatically at runtime:

![Blank Picture Control on the VI Front Panel](../../../../docs/images/image654.png "Blank Picture Control on the VI Front Panel")

The drawing palette contains VIs to draw lines, circles, text, and import images:

![Picture Functions Palette](../../../../docs/images/image655.png "Picture Functions Palette")

The 2D Picture Control has a **Clear Picture Before Drawing** property with three options:
- **0 (Never erase)**: New drawings are overlaid on top of existing drawings, accumulating graphics over time.
- **1 (Erase on first run)**: Clears the canvas when the VI starts, then accumulates drawings.
- **2 (Erase every time)**: Clears the canvas before every new draw operation. This ensures only the latest drawing is shown, but it can cause screen flickering during rapid updates.

![The Picture Control's 'Clear Picture Before Drawing' Property](../../../../docs/images/image656.png "Picture Control's Clear Before Drawing Property")

To build our Reversi board using a Picture Control, we draw the chessboard image as the background:

![Displaying an image file on a Picture Control](../../../../docs/images/image657.png "Displaying an image file on a Picture Control")

> [!NOTE]
> Note the distinction between operations: reading an image file at runtime with the Graphics Formats functions supports only BMP, JPEG, and PNG; other formats (such as GIF or TIFF) must be converted externally first — convert to PNG to keep transparency. Pasting an image onto the front panel or importing one into a Picture Ring follows different paths and may accept different formats. When in doubt, standardize on PNG, which works for pasting, importing, and runtime loading alike.

When executed, the chessboard image is rendered on the control:

![The outcome of drawing on the interface](../../../../docs/images/image658.png "The outcome of drawing on the interface")

Next, we draw the pieces dynamically. We load the piece images and draw them at the calculated cell coordinates:

![Drawing the chessboard and pieces on the Picture Control](../../../../docs/images/image659.png "Drawing the chessboard and pieces on the Picture Control")

The execution result shows the pieces drawn on the board:

![Illustration of the drawing effect](../../../../docs/images/image660.png "Illustration of the drawing effect")

If we want to package this chessboard (both its visual display and game logic) into a reusable component that other developers can drag and drop into their VIs, we can use an **XControl**. Introduced in LabVIEW 8, XControls allow you to encapsulate custom controls and behaviors into a single distributable file. We will discuss this in detail in the [XControl](ui_xcontrol) section.

## Special Interface Effects

### Window Transparency

For applications that run in the background (like media players or system monitors), you can make the Front Panel translucent.

In VI Properties, select the **Window Appearance** category, click **Customize...**, and set the **Window Run-time Transparency** percentage:

![Setting the window to translucent](../../../../docs/images/image661.png "Setting the window to translucent")

You can also adjust transparency dynamically at runtime using the **Front Panel Window -> Run VI Transparently** (`FP.RunTransparently`) and **Front Panel Window -> Transparency** (`FP.Transparency`) properties:

![The VI front panel becomes translucent during runtime](../../../../docs/images/image662.png "The VI front panel becomes translucent during runtime")

### Irregular Window Shapes

You can create non-rectangular interfaces (such as circular widgets or custom-shaped panels) by calling the Windows API.

To create an irregular interface, place your custom-shaped graphic on the Front Panel, and call Windows API functions to make the default gray background color transparent. The Block Diagram is shown below:

![Creating an irregular interface with a program](../../../../docs/images/image663.png "Creating an irregular interface with a program")

This program calls three Windows API functions: `GetWindowLong`, `SetWindowLong`, and `SetLayeredWindowAttributes`. 

> [!TIP]
> On modern 64-bit operating systems running 64-bit LabVIEW, you must call the pointer-sized `GetWindowLongPtr` and `SetWindowLongPtr` API functions instead of the older `GetWindowLong` and `SetWindowLong`, configuring the Call Library Function Node parameters as pointer-sized integers; the old functions truncate the window handle and can crash LabVIEW. Also mind DPI awareness and Windows version differences: handle values, coordinates, and the transparent region all interact with system DPI scaling, so a shaped window tuned at 100% scaling can misalign or blur at 150%, and layered-window/color-key details vary between Windows versions. If you take this route, test on the target machines' scaling and OS versions, not only on your development machine.

Additionally, you should configure the VI Properties to hide the title bar, menu bar, and scrollbars:

![Window Appearance Settings](../../../../docs/images/image664.png "Window Appearance Settings")

Before running, the Front Panel shows the pink bubble graphic on a gray background:

![Irregular Interface Running Effect](../../../../docs/images/image665.png "Irregular Interface Running Effect")

At runtime, the gray background becomes completely transparent, leaving only the pink bubble visible on the OS desktop:

![After running the program](../../../../docs/images/image666.png)

## Animation

For complex animation, call a shared library — OpenGL for 3D, for example. Do not consider the Flash animation that old material often mentions: Flash support ended at the end of 2020, so using it is both unsafe and unmaintainable; it belongs in old programs as a historical note, not in new designs as an option. For simple animations (like moving, rotating, or scaling elements), you can update the control's position/size properties dynamically or draw sequential frames.

For example, to simulate a rolling wheel:
1. Create a series of images depicting the wheel at different rotation angles.
2. Load these images into a Picture Ring control:

![Wheel Control](../../../../docs/images/image667.png "Wheel Control")

3. In a loop, increment the Picture Ring's value to rotate the wheel, and update its **Position** property to move it across the screen:

![Program Making the Wheel Roll](../../../../docs/images/image668.png "Program Making the Wheel Roll")

Combined with window transparency, this creates the effect of a wheel rolling across the desktop:

![Effect of the Wheel Rolling on the Screen](../../../../docs/images/image669.png "Effect of the Wheel Rolling on the Screen")
