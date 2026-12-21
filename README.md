# FindDupeImages

A small Ruby gem and CLI that recursively scans a directory tree and reports
images whose decoded pixel data is identical. File names, timestamps and EXIF
metadata are ignored &mdash; two files are considered duplicates only when
RMagick decodes them to exactly the same pixels.

Files larger than `MAX_FILE_SIZE` (8000 KB, defined in
[`lib/find_dupe_images.rb`](lib/find_dupe_images.rb)) are skipped to keep
memory usage bounded, because each candidate image is fully loaded into memory
by RMagick before hashing.

## How it works

For every file under the directory you pass on the command line the gem does
the following (see [`lib/find_dupe_images/finder.rb`](lib/find_dupe_images/finder.rb)):

1. Reject anything that is not a regular file or whose size exceeds
   `MAX_FILE_SIZE`.
2. Detect the MIME type with `libmagic` (via `ruby-filemagic`) and only keep
   types listed in
   [`FindDupeImages::IMAGE_MIME_TYPES`](lib/find_dupe_images/image_mime_types.rb).
3. Open the image with `Magick::Image.read` and compute
   `Digest::MD5.hexdigest(image.export_pixels_to_str)`.
   The hash is therefore over the **decoded pixel buffer**, not the raw file
   bytes, so re-encoding or metadata rewriting does not change the result as
   long as the pixel values are preserved.
4. Append a `ProcessedData` record (file name + hex digest) to a Marshal
   stream on disk (`serialized.marshal`), one entry per image, separated by
   `---_---`.
5. Once the scan finishes, read the Marshal stream back and group file names
   by digest. Any digest seen more than once is reported as a duplicate group.

Hashing one image at a time and persisting results incrementally lets the
process survive `SIGINT`: pressing `CTRL + C` stops the scan cleanly without
losing hashes that were already written.

## Requirements

- Ruby (the gem predates Bundler 2.x and was originally developed against
  Ruby 2.2; see [`.travis.yml`](.travis.yml)).
- [ImageMagick](https://imagemagick.org/) development headers, needed by the
  `rmagick` gem.
- [`libmagic`](https://man7.org/linux/man-pages/man3/libmagic.3.html), needed
  by the `ruby-filemagic` gem.
  The gemspec actively checks for it during install and raises if it is
  missing:

      Mac OS X:  brew install imagemagick libmagic
      Debian/Ubuntu: sudo apt-get install imagemagick libmagickwand-dev libmagic-dev

## Installation

Add the gem to your application's Gemfile:

```ruby
gem 'find_dupe_images'
```

and install it:

    $ bundle

Or install it standalone:

    $ gem install find_dupe_images

## Usage

The gem ships a single executable. Pass the directory whose contents you want
to scan:

    $ find_dupe_images /your/path/to/images/

**Please include the trailing slash.** The directory argument is concatenated
with `**/*` and passed to `Dir.glob` as
`Dir.glob("#{directory_path}**/*")`. Without the trailing slash the glob
degenerates to `your/path/to/images**/*`, which only lists files directly
inside the directory (and may accidentally match sibling directories whose
names share the prefix). The trailing slash makes `**/*` behave as the
expected recursive match.

If you omit the directory entirely, or pass something that is not a
directory, the CLI exits via `FindDupeImages::Error::DirectoryRequired` and
prints `ERROR: Please provide a directory`.

### Example output

While scanning, progress is written to stdout as a dot per image with a
running count every ten images, e.g.:

    Starting to process 1234 files in the directory ...

    .........(10)
    .........(20)
    ...

When finished, a report is printed. If duplicates were found:

    The following files have been detected as duplicates:

    /path/to/img_b.jpg is a duplicate of /path/to/img_a.jpg
    /path/to/img_d.png is a duplicate of /path/to/img_c.png and /path/to/img_c_copy.png

    Report:
        3 files have been ignored because they are too big!
        2 files have been ignored because they are not recognized as an image!
        It took 00:01:17 to process all files.

If no duplicates were found the first line is replaced with
`No files have been detectad as duplicates` (the typo is preserved for
backwards compatibility with existing scripts that grep the output).

### Stopping a scan

Send `SIGINT` (`CTRL + C`) to stop. The process prints
`Interrupted! Closing.` and exits. Hashes computed so far remain in the
Marshal state file and will be overwritten on the next run &mdash; the state
file is removed at the start of each run and is not meant to be resumed.

## Artifacts produced during a run

- **`serialized.marshal`** &mdash; the on-disk record of per-image
  `ProcessedData` entries. It is written relative to the gem's `lib/`
  directory (see
  [`lib/find_dupe_images/serializer.rb`](lib/find_dupe_images/serializer.rb#L47-L50)),
  so expect it to appear inside the installed gem path rather than in your
  working directory. It is deleted and re-created on every run.
- **`find_dupe_images.log`** &mdash; a Logstash-formatted log written in the
  working directory by
  [`FindDupeImages::Logger`](lib/find_dupe_images/logger.rb). Each line is a
  JSON document, either the inspected image data plus its digest or an error
  message from RMagick or the size/MIME filters. The default log level is
  `:debug`.

Both file names are listed in [`.gitignore`](.gitignore) so they are never
committed by accident.

## Troubleshooting

- **`MISSING library - Please install libmagic!`** during `bundle install` /
  `gem install`.
  The `find_dupe_images.gemspec` guards its runtime dependency on
  `ruby-filemagic` behind a `man libmagic` probe. Install `libmagic` first
  (see Requirements), then re-run the install.
- **No duplicates reported even though you expect some.**
  Double-check that you passed the directory with a trailing slash; without
  it the scan is not recursive (see Usage).
- **A known-good image is listed as "not recognized as an image".**
  The MIME type reported by `libmagic` must appear in
  [`FindDupeImages::IMAGE_MIME_TYPES`](lib/find_dupe_images/image_mime_types.rb).
  Modern formats such as HEIC/AVIF are not in that list and are filtered out.
- **A large image is reported as "too big".**
  Edit the `MAX_FILE_SIZE` constant in
  [`lib/find_dupe_images.rb`](lib/find_dupe_images.rb). It is specified in
  KB, so `MAX_FILE_SIZE = 32000` raises the cap to roughly 32 MB. Keep in
  mind that RMagick loads the full image into memory before hashing it.

## Development

After checking out the repo, run `bin/setup` to install dependencies. Then,
run `rake spec` to run the tests. You can also run `bin/console` for an
interactive prompt that will allow you to experiment.

To install this gem onto your local machine, run `bundle exec rake install`.
To release a new version, update the version number in
[`lib/find_dupe_images/version.rb`](lib/find_dupe_images/version.rb), and
then run `bundle exec rake release`, which will create a git tag for the
version, push git commits and tags, and push the `.gem` file to
[rubygems.org](https://rubygems.org).

## Contributing

Bug reports and pull requests are welcome on GitHub at
https://github.com/andywenk/find_dupe_images. This project is intended to be
a safe, welcoming space for collaboration, and contributors are expected to
adhere to the [Contributor Covenant](contributor-covenant.org) code of
conduct.
