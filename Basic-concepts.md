## Gallery API

The Gallery API is a microservice for optimizing, storing and serving images over the Internet. These images are grouped in galleries and may appear in a few different sizes.

### Galleries

Gallery is a predefined collection of images:

- `item-group`: Collection of item group images ([what is an item group?](https://github.com/storefront-community/menu-api/wiki/Basic-concepts)).
- `item`: Collection of item images  ([what is an item?](https://github.com/storefront-community/menu-api/wiki/Basic-concepts)).

### Image display

API always serves JPEG images with a few display options.

| Display   | Resolution | Quality | DPI | Size    | Purpose                                    |
| --------- | ---------- | ------- | --- | ------- | ------------------------------------------ |
| Cover     | 1920x1280  | 90%     | 72  | ~500KB  | Full-screen presentation (e.g. menu board) |
| Standard  | 720x480    | 90%     | 72  | ~100KB  | Normal use within the app                  |
| Thumbnail | 72x48      | 20%     | 72  | ~2KB    | Useful to create progressive image loading |

The `thumbnail` is automatically generated whenever the `standard` image size is created and cannot be changed directly.

### Image upload

API accepts images up to 5 MB in size. All images are optimized to 72 DPI on the fly. In addition, images will be resized when saved at a higher resolution to fit the display option.

### Image types

The API only supports images in JPG or PNG format. Any other type will be rejected.

### Image filename

The filename is composed by the combination of image ID, gallery name and display mode: `{image}.{gallery}.{display}.jpg`.

For example:

- `10.item-group.cover.jpg`
- `10.item-group.standard.jpg`
- `10.item-group.thumbnail.jpg`