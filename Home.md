# Segmenting Unicode Text

The segmenter uses a double ended queue to process the code-points (runes) of a Unicode text.

<img src="https://user-images.githubusercontent.com/4531688/49442698-94ff1680-f7ca-11e8-8cbb-226db840a97b.png" width=400 alt="Segmenter using a DeQueue">

<img src='https://g.gravizo.com/svg?
@gravizosvg
{
  "svg": {
    "@height": "450",
    "@width": "450",
    "@xmlns": "http://www.w3.org/2000/svg",
    "path": [
        { "@id": "lineAB",  "@d": "M 100 350 l 150 -300",
        "@stroke": "red",  "@stroke-width": "3",  "@fill": "none" },
      { "@id": "lineBC",  "@d": "M 250 50 l 150 300",
        "@stroke": "red",  "@stroke-width": "3",  "@fill": "none" },
      { "@d": "M 175 200 l 150 0",  "@stroke": "green",
        "@stroke-width": "3",  "@fill": "none" },
      {  "@d": "M 100 350 q 150 -300 300 0",
        "@stroke": "blue",  "@stroke-width": "5",  "@fill": "none"
      }
    ],
     "g": [
      { "@stroke": "black",  "@stroke-width": "3",  "@fill": "black",
        "circle": [
            {  "@id": "pointA",  "@cx": "100",  "@cy": "350",  "@r": "3"  },
            {  "@id": "pointB",  "@cx": "250",  "@cy": "50",  "@r": "3"  },
          {   "@id": "pointC",   "@cx": "400",  "@cy": "350",  "@r": "3"  }
        ]
      },
      {
        "@font-size": "30",  "@font-family": "sans-serif", "@fill": "black",
        "@stroke": "none",  "@text-anchor": "middle",
        "text": [
            { "@x": "100",  "@y": "350",  "@dx": "-30",  "$": "A" },
            { "@x": "250",  "@y": "50",   "@dy": "-10",   "$": "B" },
            { "@x": "400",  "@y": "350", "@dx": "30",  "$": "C" }
        ]
      }
    ]
  }
}'>