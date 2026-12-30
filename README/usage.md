To install the library, use the following command:

```shell
go get github.com/go-api-libs/themoviedb/pkg/themoviedb
```

Every call needs a token, which TMDB gives you for free: the "API Read Access Token" in the
[settings of your account](https://www.themoviedb.org/settings/api). `NewClient` reads it from `TMDB_API_TOKEN`, or
takes it from `themoviedb.WithBearer`.

### Example: Search for a Film

```go
package main

import (
	"context"
	"fmt"

	"github.com/go-api-libs/themoviedb/pkg/themoviedb"
)

func main() {
	c, err := themoviedb.NewClient()
	if err != nil {
		panic(err)
	}

	films, err := c.SearchMovies(context.Background(), themoviedb.SearchMoviesParams{Query: "Metropolis"})
	if err != nil {
		panic(err)
	}

	for _, f := range films.Results {
		fmt.Printf("%s (%d): %s\n", f.Title, f.ReleaseDate.Year, f.Overview)
	}
}
```

- `GetImage` downloads a poster, a still or a backdrop in its original size, by the path that comes with a film.
- [`example/example.go`](./example/example.go) goes further: it looks up a series and saves the posters of all its seasons.
- For tests, package `themoviedbtest` starts a server that answers as your test says, and a client that calls it.

TMDB asks everyone who uses its data to [credit it](https://www.themoviedb.org/about/logos-attribution).
