## Background
In order to achieve an effect similar to Html tags, it is first necessary to provide a basic tool for drawing multiple "elements". This tool is very primitive and does not provide any automatic settings (automatic alignment, automatic calculation of size), all parameters need to be manually set by the user.

## Object preview
Cell's root box
```java
public class Assemble {

  /**
   * Root box width
   */
  private double width;

  /**
   * Root box height
   */
  private double height;

  /**
   * All cells in root container
   */
  private List<Cell> cells;
}
```
Cell attribute
```java
public class Cell {

  /**
   * Cell Id
   */
  private String id;

  /**
   * The size of this cell is relative to the ratio of the root box
   */
  private FlatPoint size;

  /**
   * This an offset relative to the upper left corner of root box
   */
  private FlatPoint offset;

  /**
   * Label of cell
   */
  private String label;

  /**
   * This is an offset relative to the upper left corner of root box
   */
  private FlatPoint labelOffset;

  /**
   * Label font name
   */
  private String fontName;

  /**
   * Label font size
   */
  private FlatPoint fontSize;

  /**
   * Border width
   */
  private double penWidth = 1;

  /**
   * Image link
   */
  private String imgLink;

  /**
   * Border color
   */
  private Color color;

  /**
   * Font color
   */
  private Color fontColor;

  /**
   * Fill color
   */
  private Color fillColor;

  /**
   * Cell style
   */
  private NodeStyle style;

  /**
   * Cell shape (default is rectangle)
   */
  private NodeShape shape = NodeShapeEnum.RECT;
}

```
The illustration below shows how the above objects work.
![image](https://user-images.githubusercontent.com/125274994/231181996-16a0d8ad-2177-41cf-8dd0-4d690ffc15a7.png)

## The process from Html to Assemble
Because **Assemble** only provides a very primitive drawing method, it does not provide any "automatic layout" content, such as: cell alignment, cell automatic placement, size calculation, etc. So the **Html label** will be converted into **Assemble** and then rendered after compilation.
Of course, the user can also directly call the original **Assemble** to draw directly, and draw the element to any position in the box.
![image](https://user-images.githubusercontent.com/125274994/231192506-1ddab5ad-bdb0-47d2-ae40-5d212af1400b.png)
