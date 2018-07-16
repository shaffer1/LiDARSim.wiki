## Target API

`//---------------------------------------------------------------------------------`
`// USAGE EXAMPLE`
`//--------------------------------------------------------------------------------- `

`// construct a BVH`

`BVH bvh( maxLevels, maxItemsPerBin );`

`// insert a bunch of items`

`for ( int i=0; i < N; ++I )`
`{`
   `bvh.insert( bbox[ i ], items[ i ] );`
`}`

`// build the BVH`

`bvh.build( );`

`// query the BVH`
`// ....`


`//---------------------------------------------------------------------------------`
`// PROPOSED API`
`//---------------------------------------------------------------------------------`

`template< typename T>`

`class BVH`

`{`

`public:`

   `BVH(  int maxLevels, int maxItemsPerBin );`

   `void insert( const BoundingBox& b, const T& item );`

   `void build( );`

    `const T* getBinContents( int binIdx );`

   `// find bin that contains the point`

   `int findBin( const double* pt ) const;`

   `// finds the closest bins to a given point, pt`

   `void findClosestBins( const double* pt, int*& bins, int& numBins ) const;`

   `// find intersecting bins with a supplied geometric primitive ( note we can template on the first argument)`

   `void findIntersectingBins( const Ray& ray, int*& bins, int& numBins ) const;`
   `void findIntersectingBins( const BoundingBox& box, int*& bins, int& numBins ) const;`
   `void findIntersectingBins( const Sphere& sphere, int*& bins, int& numBins ) const;   `
`};`



Note:
1) We can't use STL classes in our code
2) We can make our own template classes if we want
3) He doesn't mention it, but our BVH construction should probably be bottom-up. 
   You can write a top-down constructor initially , which is easier I think, and we can add a different constructor later...


## Some Useful References
* Physically Based Rendering (access through UIUC library)
https://www.sciencedirect.com/science/article/pii/B978012800645050004X

* Real-Time Collision Detection (access through UIUC library)
https://www.sciencedirect.com/science/book/9781558607323


