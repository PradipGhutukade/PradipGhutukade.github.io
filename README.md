# Portfolio — GitHub Pages

## Add projects

Projects are grouped into five categories under [`assets/projects`](assets/projects). Each category displays up to six projects, discovered automatically by the site. No HTML or JavaScript changes are needed when adding a project.

Each category's card image is stored separately under `assets/category-covers/<category>/cover.jpg`. Replace that image to change the category card; it is independent from the project gallery covers.

For video projects, create the next numbered folder in its category and add:

```
assets/projects/<category>/project-01/
  cover.jpg
  video.mp4
```

For the **3D Modeling & Rendering** gallery, add a 16:9 `cover.jpg` to each numbered project folder. To include more images in that same project's viewer, add sequential files named `image-02.jpg` through `image-08.jpg`. Use 1920 × 1080 JPG images, ideally under 2 MB:

```
assets/projects/architectural-visualization/project-01/
  cover.jpg
  image-02.jpg
```

Use the next free project number, from `project-01` to `project-06`. Each render tile opens only images in its own folder; replace `cover.jpg` to change the tile and first image. Video covers are recommended in portrait format; videos should be MP4 (H.264). Keep videos below 25 MB where possible for faster loading.

Available category folders:

- `motion-graphics-video`
- `3d-product-animation`
- `ai-video-generation-editing`
- `architectural-visualization`
- `product-design-visualization`

## Publish

1. Push these files to the repository.
2. In GitHub, open Settings → Pages → Deploy from branch → `main` / root.
3. The site is published at `https://<username>.github.io/<repo>/`.
