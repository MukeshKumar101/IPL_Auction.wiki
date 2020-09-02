`# HTML`
`<!DOCTYPE html>`
`<html lang="en">`
  `<head>`
    `<meta charset="UTF-8" />`
    `<meta name="viewport" content="width=device-width, initial-scale=1.0" />`
    `<script`
      `src="https://kit.fontawesome.com/27b3f9c25d.js"`
      `crossorigin="anonymous"`
    `></script>`
    `<link`
      `rel="stylesheet"`
      `href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css"`
      `integrity="sha384-JcKb8q3iqJ61gNV9KGb8thSsNjpSL0n8PARn9HuZOnIxN0hoP+VmmDGMN5t9UJ0Z"`
      `crossorigin="anonymous"`
    `/>`
    `<link rel="stylesheet" href="./css/style.css" />`
    `<title>Document</title>`
  `</head>`
  `<body>`
    `<!-- players-card -->`
    `<div class="row">`
      `<div class="container">`
        `<div id="playerCard" class="col-6 mx-auto mt-3">`
          `<div class="card bg-dark text-dark border border-success p-4 rounded">`
            `<img`
              `src="https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcQumd3ec1jKtn27J1uUdpLwBJutkUr0ixZKlQ&usqp=CAU"`
              `alt=""`
              `class="card-img img-fluid"`
            `/>`
            `<!-- <div class="card-img-overlay">`
              `<div class="card-body justify-content-bottom">`
                `<img`
                  `src="data:image/jpeg;base64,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"`
                  `alt=""`
                  `class="img-thumbnail img-fluid"`
                `/>`
              `</div>`
            `</div> -->`
            `<div class="card-body text-center p-2 bg-warning">`
              `<div class="display-4 bg-dark text-white p-2">`
                `MS Dhoni <small>(IND)</small>`
              `</div>`
              `<form>`
                `<div class="form-row py-2">`
                  `<div class="col">`
                    `<label for="Role">Role</label>`
                  `</div>`
                  `<div class="col">`
                    `<input type="text" class="form-control" />`
                  `</div>`
                `</div>`
                `<div class="form-row py-2">`
                  `<div class="col">`
                    `<label for="Batting Style">Batting Style</label>`
                  `</div>`
                  `<div class="col">`
                    `<input type="text" class="form-control" />`
                  `</div>`
                `</div>`
                `<div class="form-row py-2">`
                  `<div class="col">`
                    `<label for="Bowling Style">Bowling Style</label>`
                  `</div>`
                  `<div class="col">`
                    `<input type="text" class="form-control" />`
                  `</div>`
                `</div>`
              `</form>`
              `<hr class="bg-dark" />`
              `<form class="form-inline justify-content-center">`
                `<label for="Base Price">Base Price</label>`
                `<input type="text" class="ml-4 form-control" />`
              `</form>`
            `</div>`
          `</div>`
        `</div>`
      `</div>`
    `</div>`

    `<script`
      `src="https://code.jquery.com/jquery-3.5.1.min.js"`
      `integrity="sha256-9/aliU8dGd2tb6OSsuzixeV4y/faTqgFtohetphbbj0="`
      `crossorigin="anonymous"`
    `></script>`
    `<script`
      `src="https://cdn.jsdelivr.net/npm/popper.js@1.16.1/dist/umd/popper.min.js"`
      `integrity="sha384-9/reFTGAW83EW2RDu2S0VKaIzap3H66lZH81PoYlFhbGU+6BZp6G7niu735Sk7lN"`
      `crossorigin="anonymous"`
    `></script>`
    `<script`
      `src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/js/bootstrap.min.js"`
      `integrity="sha384-B4gt1jrGC7Jh4AgTPSdUtOBvfO8shuf57BaghqFfPlYxofvL8/KUEfYiJOMMV+rV"`
      `crossorigin="anonymous"`
    `></script>`
  `</body>`
`</html>`

`***`
