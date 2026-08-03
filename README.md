# images_ds

Profile images for the Newrel development dataset.

Consumed at `https://raw.githubusercontent.com/shashwat12304/images_ds/refs/heads/main/images/profile_NNNN.jpg`
by the synthetic profiles in the `public` schema of the dev Supabase project.

The layout (`images/profile_NNNN.jpg`, branch `main`) is load-bearing — those URLs
are stored in the database, so renaming the directory or the default branch breaks
every profile photo in the app.

Source of truth is `mvp/data/linkedin/images/` in the Newrel repo; this exists only
to serve the files over HTTP.
