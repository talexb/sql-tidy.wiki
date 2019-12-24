This is the SQL::Tidy wiki page. It tracks my intermittent development efforts to get this module completed. Intermittent, because perfect is the enemy of done.

I originally built this and had it pretty much done, outputting SQL in a guttered form, where keywords were to the left of the gutter, and everything was to the right of a gutter. Then I saw some SQL formatted in a staggered format, and thought that was pretty nice as well, and decided to retro-fit the staggered format. I added a new layer of modules, moved all of the existing tests over to a guttered directly, then realized that this was all for naught, as a single formatter could probably handle both formats just by changing the operating parameters a little.

Anyway, time to crank up development and get this jalopy out of the garage and onto the highway.
