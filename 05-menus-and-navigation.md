# 5. Menus and navigation

Menus are managed in **Content → Menus**. After you change a menu, the header and footer update automatically.

## Main menu (header)

The header uses a menu called **Main menu** by default. You can pick a different one in the **Header** section settings.

Blare supports **two levels of dropdown** (a dropdown, and a fly-out inside it):

1. Open **Content → Menus → Main menu**.
2. Add your top-level items, for example *Shop*, *Lookbook*, *About*.
3. To make a dropdown, add items under *Shop* (for example *New in*, *Kicks*, *Sale*). Drag an item to the right to nest it under the item above.
4. For a second level, nest an item under a dropdown item the same way.
5. The top-level item can link to a page of its own. A good choice for *Shop* is **All products** (`/collections/all`).

On phones the same menu opens as a full-screen menu, with the dropdown items shown as small pills under their parent.

## Mega menu

On desktop, a top-level item with a dropdown can open as one wide panel instead of a small dropdown. It's on by default. To switch, open the **Header** section and set **Desktop menu style** to **Mega menu** or **Dropdown**. Phones always use the full-screen menu.

If the dropdown items have their own sub-items, each dropdown item becomes a column heading with its links under it. If not, the links show in two columns.

You can add up to two images to a panel:

1. In the **Header** section, click **Add block** and pick **Menu image**.
2. In **Menu item**, type the exact title of the top-level item it belongs to, for example *Shop*.
3. Pick an image, write a short heading and choose a link.

If you leave the image empty, the theme uses one of your product photos. If you leave the link empty, the image links to the top-level item's page. The demo has two images under *Shop*.

## Footer menus

The footer has up to **3 link lists**. In the **Footer** section, add a *Link list* block for each one and pick a menu.

The **Legal menu** setting controls the small row at the very bottom (privacy policy, terms, shipping and returns). Create a menu for it under Content → Menus and choose it there.

## Tips

- Keep the main menu to three to five top-level items so it stays readable.
- Link to collections, not individual products, so the menu does not go out of date.
- In the demo, the *Lookbook* link points to the blog (`/blogs/news`).

Related: [Header and Footer settings](03-sections-reference.md) · [Getting started](01-getting-started.md)
