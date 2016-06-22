I'm toying with whether to use a hex grid (points n/s, so that e/w runs along one of the 3 major axes) or to use a voronoi "organic" grid, maybe generated with a Halton Sequence. Maybe I do different things at different scales?


# Dimensions
Each episode takes up a chunk of space in the world like so:

` +---+---+---+ `

` | 1 | 2 | 3 | `

` +---+---+---+ `

` | 6 | 5 | 4 | `

` +---+---+---+ `

TODO: better diagram

If the E/W extent of a map is 1 unit, the N/S extent will be sqrt(3) units, which makes things line up nicely on a hex map.

Based on some calculations (see google drive), I have chosen 2^14 meters along the E/W side. You can figure out what that is N/S.

## Quadtree Representation

I've been doing some reading on Hilbert Curves as a way to organize quadtree serialization, and maybe the "Morton Code" is good enough for what I want. [Morton Z-order Curve](https://en.wikipedia.org/wiki/Z-order_curve)

If I do that, I can take big chunks of the serialized space and stuff them into pages on disk, and that'll be handy. Lining up the seams between pages with the seams between episodes seems handy. To that end, here are the constraints for episode boundaries:

* Episode 1, 2, 3's South boundary and Episode 4,5,6's North boundary is at 2* 2^14.
* Episode 1 and 6's West boundary is at 2^14
* Episode 2 and 5's West Boundary, 1 and 6's East boundary is at 2*2^14
* Episode 3 and 4's West Boundary, 2 and 5's East boundary is at 3*2^14
* Episode 3 and 4's East boundary is at 4*2^14






