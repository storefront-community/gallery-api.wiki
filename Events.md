### Events consumed/produced through message broker

Gallery API produces these events:

- `gallery.image.created`: Each created image (standard, cover and thumbnail) will trigger this event.
- `gallery.image.deleted`: Each deleted image (standard, cover and thumbnail) will trigger this event.

Gallery API responds to these [Menu API](https://github.com/storefront-community/menu-api/wiki/Events) events:

- `menu.item-group.deleted`: The images related to this item group will be deleted.
- `menu.item.deleted`: The images related to this item will be deleted.