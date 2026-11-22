# Results

Run 2026-11-22 on MINGW64_NT-10.0-26300 x86_64, step-conformance 61b6a87-dirty.

- opencascade: opencascade-rs 0.3.0 with camcraft's patches, OCCT 7.8.1
- truck: truck-stepio 0.3.0, truck-meshalgo 0.4.0 (crates.io)
- truck-master: ricosjp/truck at 88ed005
- ogeom: 0.11.5 (crates.io)
- brepkit: 4.1.49 (crates.io)
- solidcraft: c95c2bef4 2026-11-22
- solidcraft-cadmpeg: solidcraft c95c2bef4 2026-11-22 with cadmpeg 0.6.12

Each cell: whether the reader passes, how far its mesh lies from the true surface
at worst, and how long it took, the median of its repeats where it passes. The
true surface is the exact shape for the generated parts, and OpenCascade's mesh at
0.001 mm for the rest. See the README for how a reader is scored and timed. Speed
and memory follow the failures.

| part | tolerance mm | opencascade | ogeom | solidcraft | solidcraft-cadmpeg | truck | truck-master | brepkit |
|---|---|---|---|---|---|---|---|---|
| bowl_01 | 0.0125 | ok, 0.042 mm, 10.4 s | ok, 0.012 mm, 257 ms | ok, 0.012 mm, 305 ms | ok, 0.012 mm, 227 ms | timed out at 60 s | 10.000 mm off, 290 ms | could not read: read_step found no solid (it reads MANIFOLD_SOLID_BREP and BREP_WITH_VOIDS only) |
| bowl_01 | 0.05 | ok, 0.050 mm, 486 ms | ok, 0.048 mm, 68 ms | ok, 0.050 mm, 326 ms | ok, 0.050 mm, 110 ms | 53.498 mm off, 5.04 s | 0.218 mm off, 20 ms | could not read: read_step found no solid (it reads MANIFOLD_SOLID_BREP and BREP_WITH_VOIDS only) |
| bowl_01 | 0.1 | ok, 0.098 mm, 626 ms | ok, 0.082 mm, 41 ms | ok, 0.100 mm, 154 ms | ok, 0.100 mm, 74 ms | 53.503 mm off, 4.37 s | 0.416 mm off, 26 ms | could not read: read_step found no solid (it reads MANIFOLD_SOLID_BREP and BREP_WITH_VOIDS only) |
| bowl_01 | 0.5 | ok, 0.464 mm, 129 ms | ok, 0.416 mm, 26 ms | ok, 0.426 mm, 259 ms | ok, 0.426 mm, 105 ms | 53.546 mm off, 19 ms | 2.111 mm off, 22 ms | could not read: read_step found no solid (it reads MANIFOLD_SOLID_BREP and BREP_WITH_VOIDS only) |
| door_handle_guide | 0.0125 | ok, 0.008 mm, 229 ms | ok, 0.009 mm, 45 ms | ok, 0.012 mm, 314 ms | ok, 0.012 mm, 139 ms | ok, 0.012 mm, 45 ms | ok, 0.012 mm, 45 ms | ok, 0.017 mm, 23 ms |
| door_handle_guide | 0.05 | ok, 0.020 mm, 208 ms | ok, 0.034 mm, 42 ms | ok, 0.046 mm, 296 ms | ok, 0.046 mm, 116 ms | ok, 0.044 mm, 32 ms | ok, 0.044 mm, 37 ms | ok, 0.064 mm, 16 ms |
| door_handle_guide | 0.1 | ok, 0.020 mm, 175 ms | ok, 0.061 mm, 39 ms | ok, 0.066 mm, 222 ms | ok, 0.066 mm, 78 ms | ok, 0.089 mm, 26 ms | ok, 0.089 mm, 25 ms | ok, 0.039 mm, 13 ms |
| door_handle_guide | 0.5 | ok, 0.020 mm, 118 ms | ok, 0.061 mm, 32 ms | ok, 0.242 mm, 162 ms | ok, 0.242 mm, 77 ms | ok, 0.353 mm, 24 ms | ok, 0.353 mm, 24 ms | ok, 0.039 mm, 11 ms |
| freeform_panel | 0.0125 | 0.605 mm off, 5.91 s | 0.096 mm off, 1.82 s | 9.495 mm off, 1.62 s | 9.495 mm off, 1.07 s | timed out at 60 s | 12.172 mm off, 15.9 s | 14.374 mm off, 1.40 s |
| freeform_panel | 0.05 | 0.586 mm off, 1.49 s | ok, 0.152 mm, 1.17 s | 4.235 mm off, 1.03 s | 4.235 mm off, 465 ms | 12.172 mm off, 28.5 s | 12.172 mm off, 2.53 s | 14.374 mm off, 770 ms |
| freeform_panel | 0.1 | 0.602 mm off, 717 ms | ok, 0.160 mm, 513 ms | 4.249 mm off, 1.41 s | 4.249 mm off, 357 ms | 12.172 mm off, 8.16 s | 12.172 mm off, 1.25 s | 14.374 mm off, 510 ms |
| freeform_panel | 0.5 | ok, 0.481 mm, 336 ms | ok, 1.187 mm, 248 ms | ok, 0.609 mm, 1.23 s | ok, 0.609 mm, 450 ms | 12.172 mm off, 2.10 s | 12.172 mm off, 217 ms | nothing of the mesh lies on the file's face #2114; a missing face is a hole in the part, 31.436 mm off |
| hinge_jig | 0.0125 | ok, 0.000 mm, 69 ms | ok, 0.000 mm, 19 ms | ok, 0.000 mm, 50 ms | ok, 0.000 mm, 35 ms | ok, 0.000 mm, 18 ms | ok, 0.000 mm, 18 ms | ok, 0.000 mm, 8.8 ms |
| hinge_jig | 0.05 | ok, 0.000 mm, 55 ms | ok, 0.000 mm, 18 ms | ok, 0.000 mm, 48 ms | ok, 0.000 mm, 32 ms | ok, 0.000 mm, 17 ms | ok, 0.000 mm, 18 ms | ok, 0.000 mm, 10 ms |
| hinge_jig | 0.1 | ok, 0.000 mm, 56 ms | ok, 0.000 mm, 16 ms | ok, 0.000 mm, 46 ms | ok, 0.000 mm, 24 ms | ok, 0.000 mm, 13 ms | ok, 0.000 mm, 15 ms | ok, 0.000 mm, 7.5 ms |
| hinge_jig | 0.5 | ok, 0.000 mm, 63 ms | ok, 0.000 mm, 17 ms | ok, 0.000 mm, 32 ms | ok, 0.000 mm, 24 ms | ok, 0.000 mm, 14 ms | ok, 0.000 mm, 18 ms | ok, 0.000 mm, 9.1 ms |
| lego_3_pins | 0.0125 | ok, 0.008 mm, 648 ms | ok, 0.012 mm, 113 ms | ok, 0.012 mm, 720 ms | ok, 0.012 mm, 307 ms | ok, 0.012 mm, 79 ms | ok, 0.012 mm, 82 ms | ok, 0.017 mm, 51 ms |
| lego_3_pins | 0.05 | ok, 0.030 mm, 379 ms | ok, 0.044 mm, 82 ms | ok, 0.049 mm, 672 ms | ok, 0.049 mm, 250 ms | ok, 0.048 mm, 65 ms | ok, 0.048 mm, 63 ms | ok, 0.096 mm, 35 ms |
| lego_3_pins | 0.1 | ok, 0.058 mm, 326 ms | ok, 0.061 mm, 79 ms | ok, 0.066 mm, 659 ms | ok, 0.066 mm, 245 ms | ok, 0.094 mm, 56 ms | ok, 0.094 mm, 56 ms | ok, 0.183 mm, 31 ms |
| lego_3_pins | 0.5 | ok, 0.067 mm, 304 ms | ok, 0.177 mm, 72 ms | ok, 0.298 mm, 634 ms | ok, 0.298 mm, 225 ms | ok, 0.498 mm, 49 ms | ok, 0.498 mm, 55 ms | ok, 0.140 mm, 32 ms |
| lego_4x2_01 | 0.0125 | ok, 0.008 mm, 381 ms | ok, 0.012 mm, 55 ms | ok, 0.012 mm, 433 ms | ok, 0.012 mm, 114 ms | ok, 0.012 mm, 36 ms | ok, 0.012 mm, 35 ms | ok, 0.017 mm, 25 ms |
| lego_4x2_01 | 0.05 | ok, 0.030 mm, 142 ms | ok, 0.044 mm, 34 ms | ok, 0.049 mm, 236 ms | ok, 0.049 mm, 94 ms | ok, 0.048 mm, 27 ms | ok, 0.048 mm, 27 ms | ok, 0.096 mm, 20 ms |
| lego_4x2_01 | 0.1 | ok, 0.058 mm, 125 ms | ok, 0.061 mm, 35 ms | ok, 0.066 mm, 423 ms | ok, 0.066 mm, 143 ms | ok, 0.094 mm, 36 ms | ok, 0.094 mm, 39 ms | ok, 0.183 mm, 26 ms |
| lego_4x2_01 | 0.5 | ok, 0.067 mm, 194 ms | ok, 0.177 mm, 43 ms | ok, 0.298 mm, 421 ms | ok, 0.298 mm, 135 ms | ok, 0.498 mm, 35 ms | ok, 0.498 mm, 36 ms | ok, 0.140 mm, 25 ms |
| rail_guide | 0.0125 | ok, 0.007 mm, 394 ms | ok, 0.012 mm, 58 ms | ok, 0.011 mm, 423 ms | ok, 0.011 mm, 178 ms | ok, 0.012 mm, 56 ms | ok, 0.012 mm, 45 ms | ok, 0.014 mm, 24 ms |
| rail_guide | 0.05 | ok, 0.028 mm, 210 ms | ok, 0.048 mm, 48 ms | ok, 0.045 mm, 370 ms | ok, 0.045 mm, 159 ms | ok, 0.048 mm, 46 ms | ok, 0.048 mm, 48 ms | ok, 0.039 mm, 19 ms |
| rail_guide | 0.1 | ok, 0.047 mm, 232 ms | ok, 0.048 mm, 48 ms | ok, 0.065 mm, 375 ms | ok, 0.065 mm, 171 ms | ok, 0.095 mm, 38 ms | ok, 0.095 mm, 34 ms | ok, 0.078 mm, 18 ms |
| rail_guide | 0.5 | ok, 0.069 mm, 176 ms | ok, 0.122 mm, 44 ms | ok, 0.483 mm, 297 ms | ok, 0.483 mm, 127 ms | ok, 0.483 mm, 42 ms | ok, 0.483 mm, 30 ms | ok, 0.078 mm, 14 ms |
| sled_base | 0.0125 | ok, 0.014 mm, 934 ms | ok, 0.012 mm, 141 ms | ok, 0.012 mm, 932 ms | ok, 0.012 mm, 470 ms | 0.069 mm off, 291 ms | ok, 0.021 mm, 151 ms | 3.792 mm off, 63 ms |
| sled_base | 0.05 | ok, 0.052 mm, 1.04 s | ok, 0.048 mm, 141 ms | ok, 0.049 mm, 1.18 s | ok, 0.049 mm, 387 ms | ok, 0.084 mm, 129 ms | 0.818 mm off, 94 ms | 4.149 mm off, 39 ms |
| sled_base | 0.1 | ok, 0.094 mm, 539 ms | ok, 0.097 mm, 123 ms | ok, 0.097 mm, 1.33 s | ok, 0.097 mm, 543 ms | timed out at 60 s | ok, 0.223 mm, 84 ms | 4.111 mm off, 33 ms |
| sled_base | 0.5 | ok, 0.349 mm, 591 ms | ok, 0.252 mm, 161 ms | ok, 0.483 mm, 1.46 s | ok, 0.483 mm, 565 ms | 4.953 mm off, 142 ms | ok, 0.621 mm, 132 ms | face 357 empty, 5.959 mm off |
| cone_point | 0.0125 | ok, 0.011 mm, 47 ms | ok, 0.012 mm, 12 ms | ok, 0.012 mm, 34 ms | ok, 0.012 mm, 22 ms | outside the file by 0.3 mm on +Y, 30.000 mm off | outside the file by 0.3 mm on +Y, 30.000 mm off | 14.813 mm off, 9.5 ms |
| cone_point | 0.05 | ok, 0.039 mm, 25 ms | ok, 0.048 mm, 11 ms | ok, 0.046 mm, 31 ms | ok, 0.046 mm, 20 ms | outside the file by 0.3 mm on +Y, 30.000 mm off | outside the file by 0.3 mm on +Y, 30.000 mm off | 14.813 mm off, 8.8 ms |
| cone_point | 0.1 | ok, 0.073 mm, 21 ms | ok, 0.048 mm, 15 ms | ok, 0.053 mm, 28 ms | ok, 0.053 mm, 19 ms | outside the file by 0.2 mm on +Y, 30.000 mm off | outside the file by 0.2 mm on +Y, 30.000 mm off | face 1 empty, 30.000 mm off |
| cone_point | 0.5 | ok, 0.205 mm, 20 ms | ok, 0.192 mm, 12 ms | ok, 0.053 mm, 27 ms | ok, 0.053 mm, 18 ms | 30.000 mm off, 13 ms | 30.000 mm off, 14 ms | face 1 empty, 30.000 mm off |
| cone_point_vertex | 0.0125 | ok, 0.011 mm, 45 ms | ok, 0.012 mm, 12 ms | ok, 0.012 mm, 32 ms | ok, 0.012 mm, 23 ms | outside the file by 0.3 mm on +Y, 30.000 mm off | outside the file by 0.3 mm on +Y, 30.000 mm off | could not read: parse error: failed to create wire from edge loop #44: empty wire — at least one |
| cone_point_vertex | 0.05 | ok, 0.039 mm, 27 ms | ok, 0.048 mm, 9.2 ms | ok, 0.046 mm, 30 ms | ok, 0.046 mm, 20 ms | outside the file by 0.3 mm on +Y, 30.000 mm off | outside the file by 0.3 mm on +Y, 30.000 mm off | could not read: parse error: failed to create wire from edge loop #44: empty wire — at least one |
| cone_point_vertex | 0.1 | ok, 0.073 mm, 22 ms | ok, 0.048 mm, 14 ms | ok, 0.053 mm, 28 ms | ok, 0.053 mm, 20 ms | outside the file by 0.2 mm on +Y, 30.000 mm off | outside the file by 0.2 mm on +Y, 30.000 mm off | could not read: parse error: failed to create wire from edge loop #44: empty wire — at least one |
| cone_point_vertex | 0.5 | ok, 0.205 mm, 22 ms | ok, 0.192 mm, 18 ms | ok, 0.053 mm, 28 ms | ok, 0.053 mm, 18 ms | short of the vertices by 29.5 mm on +Z, 30.000 mm off | short of the vertices by 29.5 mm on +Z, 30.000 mm off | could not read: parse error: failed to create wire from edge loop #44: empty wire — at least one |
| cylinder | 0.0125 | ok, 0.006 mm, 24 ms | ok, 0.012 mm, 11 ms | ok, 0.012 mm, 31 ms | ok, 0.012 mm, 23 ms | ok, 0.012 mm, 9.2 ms | ok, 0.012 mm, 10 ms | 14.469 mm off, 11 ms |
| cylinder | 0.05 | ok, 0.024 mm, 24 ms | ok, 0.048 mm, 12 ms | ok, 0.046 mm, 26 ms | ok, 0.046 mm, 18 ms | ok, 0.048 mm, 9.1 ms | ok, 0.048 mm, 11 ms | 14.469 mm off, 15 ms |
| cylinder | 0.1 | ok, 0.048 mm, 20 ms | ok, 0.048 mm, 11 ms | ok, 0.053 mm, 27 ms | ok, 0.053 mm, 19 ms | ok, 0.093 mm, 8.5 ms | ok, 0.093 mm, 12 ms | 14.469 mm off, 13 ms |
| cylinder | 0.5 | ok, 0.073 mm, 21 ms | ok, 0.192 mm, 12 ms | ok, 0.207 mm, 24 ms | ok, 0.207 mm, 17 ms | ok, 0.489 mm, 7.4 ms | ok, 0.489 mm, 10 ms | 14.470 mm off, 9.9 ms |
| cylinder_inch | 0.0125 | ok, 0.006 mm, 24 ms | ok, 0.012 mm, 15 ms | ok, 0.012 mm, 31 ms | ok, 0.012 mm, 23 ms | ok, 0.012 mm, 9.2 ms | ok, 0.012 mm, 9.2 ms | outside the file by 15.4 mm on -Z, 25.400 mm off |
| cylinder_inch | 0.05 | ok, 0.024 mm, 21 ms | ok, 0.048 mm, 9.6 ms | ok, 0.046 mm, 25 ms | ok, 0.046 mm, 18 ms | ok, 0.048 mm, 9.0 ms | ok, 0.048 mm, 11 ms | outside the file by 15.3 mm on -Z, 25.400 mm off |
| cylinder_inch | 0.1 | ok, 0.048 mm, 22 ms | ok, 0.048 mm, 9.3 ms | ok, 0.053 mm, 23 ms | ok, 0.053 mm, 15 ms | ok, 0.093 mm, 9.0 ms | ok, 0.093 mm, 11 ms | outside the file by 15.3 mm on -Z, 25.400 mm off |
| cylinder_inch | 0.5 | ok, 0.073 mm, 21 ms | ok, 0.192 mm, 11 ms | ok, 0.207 mm, 22 ms | ok, 0.207 mm, 13 ms | ok, 0.489 mm, 8.8 ms | ok, 0.489 mm, 10 ms | outside the file by 14.9 mm on -Z, 25.400 mm off |
| cylinder_nurbs | 0.0125 | ok, 0.006 mm, 38 ms | ok, 0.012 mm, 18 ms | ok, 0.012 mm, 32 ms | ok, 0.012 mm, 26 ms | ok, 0.012 mm, 99 ms | ok, 0.012 mm, 48 ms | ok, 0.013 mm, 20 ms |
| cylinder_nurbs | 0.05 | ok, 0.025 mm, 39 ms | ok, 0.046 mm, 17 ms | ok, 0.046 mm, 43 ms | ok, 0.046 mm, 25 ms | ok, 0.050 mm, 24 ms | ok, 0.050 mm, 24 ms | ok, 0.040 mm, 16 ms |
| cylinder_nurbs | 0.1 | ok, 0.049 mm, 30 ms | ok, 0.053 mm, 13 ms | ok, 0.053 mm, 31 ms | ok, 0.053 mm, 22 ms | ok, 0.053 mm, 17 ms | ok, 0.053 mm, 16 ms | ok, 0.040 mm, 13 ms |
| cylinder_nurbs | 0.5 | ok, 0.077 mm, 32 ms | ok, 0.207 mm, 13 ms | ok, 0.207 mm, 44 ms | ok, 0.207 mm, 34 ms | ok, 0.207 mm, 13 ms | ok, 0.207 mm, 14 ms | ok, 0.040 mm, 10 ms |
| cylinder_placed | 0.0125 | ok, 0.006 mm, 29 ms | ok, 0.012 mm, 16 ms | ok, 0.012 mm, 32 ms | ok, 0.012 mm, 23 ms | outside the file by 40.0 mm on -X, 56.630 mm off | ok, 0.012 mm, 12 ms | outside the file by 40.0 mm on -X, 56.957 mm off |
| cylinder_placed | 0.05 | ok, 0.024 mm, 22 ms | ok, 0.048 mm, 11 ms | ok, 0.046 mm, 28 ms | ok, 0.046 mm, 17 ms | outside the file by 39.9 mm on -X, 56.630 mm off | ok, 0.048 mm, 11 ms | outside the file by 39.9 mm on -X, 56.948 mm off |
| cylinder_placed | 0.1 | ok, 0.048 mm, 21 ms | ok, 0.048 mm, 13 ms | ok, 0.053 mm, 25 ms | ok, 0.053 mm, 16 ms | outside the file by 39.8 mm on -X, 56.667 mm off | ok, 0.093 mm, 9.4 ms | outside the file by 39.9 mm on -X, 57.025 mm off |
| cylinder_placed | 0.5 | ok, 0.073 mm, 23 ms | ok, 0.192 mm, 13 ms | ok, 0.207 mm, 25 ms | ok, 0.207 mm, 15 ms | outside the file by 39.5 mm on -X, 56.851 mm off | ok, 0.489 mm, 11 ms | outside the file by 39.3 mm on -X, 56.947 mm off |
| cylinder_seam | 0.0125 | ok, 0.006 mm, 24 ms | ok, 0.012 mm, 10 ms | ok, 0.012 mm, 28 ms | ok, 0.012 mm, 22 ms | ok, 0.012 mm, 8.5 ms | ok, 0.012 mm, 10 ms | ok, 0.012 mm, 8.6 ms |
| cylinder_seam | 0.05 | ok, 0.024 mm, 22 ms | ok, 0.048 mm, 9.2 ms | ok, 0.046 mm, 23 ms | ok, 0.046 mm, 18 ms | ok, 0.048 mm, 9.8 ms | ok, 0.048 mm, 11 ms | ok, 0.048 mm, 8.8 ms |
| cylinder_seam | 0.1 | ok, 0.048 mm, 21 ms | ok, 0.048 mm, 9.8 ms | ok, 0.053 mm, 23 ms | ok, 0.053 mm, 15 ms | ok, 0.093 mm, 8.4 ms | ok, 0.093 mm, 11 ms | ok, 0.093 mm, 10 ms |
| cylinder_seam | 0.5 | ok, 0.073 mm, 23 ms | ok, 0.192 mm, 13 ms | ok, 0.207 mm, 23 ms | ok, 0.207 mm, 14 ms | ok, 0.489 mm, 10 ms | ok, 0.489 mm, 7.3 ms | ok, 0.152 mm, 8.5 ms |
| cylinder_twice | 0.0125 | ok, 0.006 mm, 25 ms | ok, 0.012 mm, 12 ms | ok, 0.012 mm, 29 ms | ok, 0.012 mm, 30 ms | short of the vertices by 80.0 mm on +X, 80.555 mm off | ok, 0.012 mm, 9.7 ms | short of the vertices by 80.0 mm on +X, 81.677 mm off |
| cylinder_twice | 0.05 | ok, 0.024 mm, 21 ms | ok, 0.048 mm, 12 ms | ok, 0.046 mm, 23 ms | ok, 0.046 mm, 23 ms | short of the vertices by 79.9 mm on +X, 80.595 mm off | ok, 0.048 mm, 12 ms | short of the vertices by 79.9 mm on +X, 81.716 mm off |
| cylinder_twice | 0.1 | ok, 0.048 mm, 21 ms | ok, 0.048 mm, 15 ms | ok, 0.053 mm, 21 ms | ok, 0.053 mm, 18 ms | short of the vertices by 79.9 mm on +X, 80.623 mm off | ok, 0.093 mm, 10.0 ms | short of the vertices by 79.9 mm on +X, 81.741 mm off |
| cylinder_twice | 0.5 | ok, 0.073 mm, 20 ms | ok, 0.192 mm, 10 ms | ok, 0.207 mm, 23 ms | ok, 0.207 mm, 16 ms | short of the vertices by 79.5 mm on +X, 80.623 mm off | ok, 0.489 mm, 13 ms | short of the vertices by 79.7 mm on +X, 81.708 mm off |
| dome | 0.0125 | ok, 0.012 mm, 177 ms | ok, 0.006 mm, 47 ms | ok, 0.012 mm, 46 ms | ok, 0.012 mm, 35 ms | ok, 0.024 mm, 16 ms | ok, 0.024 mm, 16 ms | ok, 0.012 mm, 70 ms |
| dome | 0.05 | ok, 0.048 mm, 43 ms | ok, 0.024 mm, 17 ms | ok, 0.047 mm, 34 ms | ok, 0.047 mm, 34 ms | ok, 0.091 mm, 16 ms | ok, 0.091 mm, 16 ms | ok, 0.049 mm, 34 ms |
| dome | 0.1 | ok, 0.083 mm, 49 ms | ok, 0.096 mm, 19 ms | ok, 0.095 mm, 57 ms | ok, 0.095 mm, 32 ms | ok, 0.191 mm, 15 ms | ok, 0.191 mm, 16 ms | ok, 0.096 mm, 24 ms |
| dome | 0.5 | ok, 0.345 mm, 38 ms | ok, 0.383 mm, 18 ms | ok, 0.415 mm, 38 ms | ok, 0.415 mm, 19 ms | ok, 0.797 mm, 9.2 ms | ok, 0.797 mm, 8.9 ms | ok, 0.304 mm, 9.1 ms |
| dome_nurbs | 0.0125 | ok, 0.013 mm, 578 ms | ok, 0.007 mm, 83 ms | ok, 0.012 mm, 60 ms | ok, 0.012 mm, 58 ms | ok, 0.008 mm, 74 ms | ok, 0.008 mm, 43 ms | 3.906 mm off, 122 ms |
| dome_nurbs | 0.05 | ok, 0.050 mm, 224 ms | ok, 0.027 mm, 45 ms | ok, 0.047 mm, 68 ms | ok, 0.047 mm, 38 ms | ok, 0.032 mm, 39 ms | ok, 0.032 mm, 28 ms | 3.907 mm off, 54 ms |
| dome_nurbs | 0.1 | ok, 0.087 mm, 128 ms | ok, 0.094 mm, 20 ms | ok, 0.095 mm, 37 ms | ok, 0.095 mm, 21 ms | ok, 0.131 mm, 19 ms | ok, 0.100 mm, 16 ms | 3.913 mm off, 15 ms |
| dome_nurbs | 0.5 | ok, 0.400 mm, 31 ms | ok, 0.414 mm, 11 ms | ok, 0.415 mm, 32 ms | ok, 0.415 mm, 17 ms | ok, 0.538 mm, 9.9 ms | ok, 0.538 mm, 9.9 ms | 3.938 mm off, 12 ms |
| far_cylinder | 0.0125 | ok, 0.006 mm, 26 ms | ok, 0.012 mm, 16 ms | ok, 0.012 mm, 61 ms | ok, 0.012 mm, 33 ms | ok, 0.012 mm, 16 ms | ok, 0.012 mm, 21 ms | 14.469 mm off, 21 ms |
| far_cylinder | 0.05 | ok, 0.024 mm, 30 ms | ok, 0.048 mm, 11 ms | ok, 0.046 mm, 58 ms | ok, 0.046 mm, 24 ms | ok, 0.048 mm, 11 ms | ok, 0.048 mm, 12 ms | 14.469 mm off, 16 ms |
| far_cylinder | 0.1 | ok, 0.048 mm, 26 ms | ok, 0.048 mm, 13 ms | ok, 0.053 mm, 57 ms | ok, 0.053 mm, 17 ms | ok, 0.093 mm, 10 ms | ok, 0.093 mm, 11 ms | 14.469 mm off, 12 ms |
| far_cylinder | 0.5 | ok, 0.073 mm, 23 ms | ok, 0.192 mm, 13 ms | ok, 0.207 mm, 58 ms | ok, 0.207 mm, 24 ms | ok, 0.489 mm, 14 ms | ok, 0.489 mm, 15 ms | 14.470 mm off, 19 ms |
| grooved_shaft | 0.0125 | ok, 0.006 mm, 2.83 s | ok, 0.012 mm, 388 ms | ok, 0.012 mm, 3.07 s | ok, 0.012 mm, 1.71 s | ok, 0.012 mm, 348 ms | ok, 0.012 mm, 337 ms | ok, 0.012 mm, 178 ms |
| grooved_shaft | 0.05 | ok, 0.024 mm, 1.48 s | ok, 0.048 mm, 242 ms | ok, 0.046 mm, 2.54 s | ok, 0.046 mm, 1.10 s | ok, 0.048 mm, 200 ms | ok, 0.048 mm, 200 ms | ok, 0.048 mm, 89 ms |
| grooved_shaft | 0.1 | ok, 0.048 mm, 1.10 s | ok, 0.048 mm, 238 ms | ok, 0.053 mm, 2.41 s | ok, 0.053 mm, 1.04 s | ok, 0.093 mm, 173 ms | ok, 0.093 mm, 172 ms | ok, 0.093 mm, 72 ms |
| grooved_shaft | 0.5 | ok, 0.073 mm, 1.02 s | ok, 0.189 mm, 240 ms | ok, 0.207 mm, 2.24 s | ok, 0.207 mm, 862 ms | ok, 0.489 mm, 133 ms | ok, 0.489 mm, 140 ms | ok, 0.152 mm, 59 ms |
| plate_100_holes | 0.0125 | ok, 0.005 mm, 778 ms | ok, 0.005 mm, 115 ms | ok, 0.005 mm, 766 ms | ok, 0.005 mm, 287 ms | ok, 0.012 mm, 227 ms | ok, 0.012 mm, 227 ms | ok, 0.012 mm, 101 ms |
| plate_100_holes | 0.05 | ok, 0.022 mm, 444 ms | ok, 0.019 mm, 69 ms | ok, 0.020 mm, 687 ms | ok, 0.020 mm, 210 ms | ok, 0.049 mm, 90 ms | ok, 0.049 mm, 91 ms | ok, 0.046 mm, 54 ms |
| plate_100_holes | 0.1 | ok, 0.025 mm, 442 ms | ok, 0.077 mm, 55 ms | ok, 0.082 mm, 652 ms | ok, 0.082 mm, 166 ms | ok, 0.087 mm, 67 ms | ok, 0.087 mm, 68 ms | ok, 0.046 mm, 51 ms |
| plate_100_holes | 0.5 | ok, 0.025 mm, 448 ms | ok, 0.077 mm, 52 ms | ok, 0.303 mm, 630 ms | ok, 0.303 mm, 141 ms | ok, 0.402 mm, 41 ms | ok, 0.402 mm, 43 ms | ok, 0.046 mm, 51 ms |
| plate_900_holes | 0.0125 | ok, 0.006 mm, 23.1 s | ok, 0.004 mm, 968 ms | ok, 0.005 mm, 6.47 s | ok, 0.005 mm, 2.22 s | ok, 0.012 mm, 11.1 s | ok, 0.012 mm, 11.5 s | ok, 0.012 mm, 4.36 s |
| plate_900_holes | 0.05 | ok, 0.022 mm, 11.1 s | ok, 0.017 mm, 546 ms | ok, 0.019 mm, 5.85 s | ok, 0.019 mm, 1.59 s | ok, 0.049 mm, 2.65 s | ok, 0.049 mm, 2.81 s | ok, 0.046 mm, 1.99 s |
| plate_900_holes | 0.1 | ok, 0.025 mm, 11.2 s | ok, 0.077 mm, 388 ms | ok, 0.083 mm, 5.53 s | ok, 0.083 mm, 1.24 s | ok, 0.087 mm, 1.55 s | ok, 0.087 mm, 1.61 s | ok, 0.046 mm, 1.90 s |
| plate_900_holes | 0.5 | ok, 0.025 mm, 11.2 s | ok, 0.077 mm, 401 ms | ok, 0.304 mm, 5.39 s | ok, 0.304 mm, 1.08 s | ok, 0.401 mm, 485 ms | ok, 0.401 mm, 511 ms | ok, 0.046 mm, 1.99 s |
| sheet_disc | 0.0125 | ok, 0.006 mm, 246 ms | ok, 0.008 mm, 48 ms | ok, 0.009 mm, 50 ms | ok, 0.009 mm, 39 ms | ok, 0.012 mm, 29 ms | ok, 0.012 mm, 31 ms | 8.906 mm off, 52 ms |
| sheet_disc | 0.05 | ok, 0.025 mm, 93 ms | ok, 0.030 mm, 28 ms | ok, 0.037 mm, 38 ms | ok, 0.037 mm, 29 ms | ok, 0.050 mm, 17 ms | ok, 0.050 mm, 18 ms | 8.906 mm off, 27 ms |
| sheet_disc | 0.1 | ok, 0.050 mm, 67 ms | ok, 0.030 mm, 28 ms | ok, 0.037 mm, 37 ms | ok, 0.037 mm, 30 ms | ok, 0.099 mm, 13 ms | ok, 0.099 mm, 15 ms | 8.907 mm off, 18 ms |
| sheet_disc | 0.5 | ok, 0.249 mm, 34 ms | ok, 0.120 mm, 21 ms | ok, 0.443 mm, 30 ms | ok, 0.443 mm, 24 ms | ok, 0.495 mm, 11 ms | ok, 0.495 mm, 10.0 ms | 8.920 mm off, 11 ms |
| tiny_pin | 0.0125 | ok, 0.002 mm, 20 ms | ok, 0.005 mm, 11 ms | ok, 0.005 mm, 22 ms | ok, 0.005 mm, 13 ms | ok, 0.012 mm, 9.1 ms | ok, 0.012 mm, 13 ms | outside the file by 0.7 mm on -Z, 1.000 mm off |
| tiny_pin | 0.05 | ok, 0.002 mm, 20 ms | ok, 0.005 mm, 11 ms | ok, 0.019 mm, 23 ms | ok, 0.019 mm, 14 ms | ok, 0.048 mm, 9.0 ms | ok, 0.048 mm, 8.9 ms | face 0 empty, 1000.000 mm off |
| tiny_pin | 0.1 | ok, 0.002 mm, 19 ms | ok, 0.005 mm, 10 ms | ok, 0.073 mm, 19 ms | ok, 0.073 mm, 14 ms | ok, 0.073 mm, 7.1 ms | ok, 0.073 mm, 7.3 ms | face 0 empty, 1000.000 mm off |
| tiny_pin | 0.5 | ok, 0.002 mm, 20 ms | ok, 0.005 mm, 9.9 ms | ok, 0.073 mm, 22 ms | ok, 0.073 mm, 13 ms | ok, 0.125 mm, 9.0 ms | ok, 0.125 mm, 7.6 ms | face 0 empty, 1000.000 mm off |
| torus_ring | 0.0125 | ok, 0.016 mm, 206 ms | ok, 0.008 mm, 36 ms | ok, 0.012 mm, 52 ms | ok, 0.012 mm, 37 ms | ok, 0.024 mm, 15 ms | ok, 0.024 mm, 19 ms | ok, 0.012 mm, 24 ms |
| torus_ring | 0.05 | ok, 0.062 mm, 56 ms | ok, 0.030 mm, 19 ms | ok, 0.049 mm, 37 ms | ok, 0.049 mm, 21 ms | ok, 0.091 mm, 10 ms | ok, 0.091 mm, 12 ms | ok, 0.053 mm, 11 ms |
| torus_ring | 0.1 | ok, 0.108 mm, 39 ms | ok, 0.096 mm, 14 ms | ok, 0.094 mm, 37 ms | ok, 0.094 mm, 20 ms | ok, 0.189 mm, 13 ms | ok, 0.189 mm, 11 ms | ok, 0.105 mm, 10 ms |
| torus_ring | 0.5 | ok, 0.213 mm, 27 ms | ok, 0.447 mm, 11 ms | ok, 0.493 mm, 33 ms | ok, 0.493 mm, 15 ms | ok, 0.813 mm, 8.0 ms | ok, 0.813 mm, 11 ms | ok, 0.390 mm, 8.4 ms |
| torus_ring_nurbs | 0.0125 | ok, 0.011 mm, 431 ms | ok, 0.008 mm, 48 ms | ok, 0.012 mm, 57 ms | ok, 0.012 mm, 43 ms | ok, 0.009 mm, 94 ms | ok, 0.010 mm, 44 ms | 0.132 mm off, 92 ms |
| torus_ring_nurbs | 0.05 | ok, 0.050 mm, 97 ms | ok, 0.033 mm, 22 ms | ok, 0.049 mm, 44 ms | ok, 0.049 mm, 28 ms | ok, 0.037 mm, 31 ms | ok, 0.041 mm, 17 ms | 0.362 mm off, 30 ms |
| torus_ring_nurbs | 0.1 | ok, 0.094 mm, 78 ms | ok, 0.088 mm, 18 ms | ok, 0.094 mm, 42 ms | ok, 0.094 mm, 22 ms | ok, 0.088 mm, 23 ms | ok, 0.088 mm, 17 ms | 0.630 mm off, 19 ms |
| torus_ring_nurbs | 0.5 | ok, 0.463 mm, 32 ms | ok, 0.411 mm, 14 ms | ok, 0.493 mm, 39 ms | ok, 0.493 mm, 20 ms | ok, 0.614 mm, 12 ms | ok, 0.441 mm, 11 ms | ok, 0.675 mm, 10 ms |
| washer | 0.0125 | ok, 0.006 mm, 38 ms | ok, 0.006 mm, 16 ms | ok, 0.007 mm, 34 ms | ok, 0.007 mm, 21 ms | ok, 0.012 mm, 10.0 ms | ok, 0.012 mm, 8.7 ms | 1.000 mm off, 13 ms |
| washer | 0.05 | ok, 0.025 mm, 26 ms | ok, 0.024 mm, 10 ms | ok, 0.027 mm, 31 ms | ok, 0.027 mm, 17 ms | ok, 0.049 mm, 11 ms | ok, 0.049 mm, 10 ms | 1.000 mm off, 11 ms |
| washer | 0.1 | ok, 0.049 mm, 23 ms | ok, 0.096 mm, 12 ms | ok, 0.093 mm, 28 ms | ok, 0.093 mm, 16 ms | ok, 0.096 mm, 12 ms | ok, 0.096 mm, 11 ms | 1.000 mm off, 9.0 ms |
| washer | 0.5 | ok, 0.146 mm, 22 ms | ok, 0.384 mm, 9.1 ms | ok, 0.415 mm, 26 ms | ok, 0.415 mm, 15 ms | ok, 0.495 mm, 8.8 ms | ok, 0.495 mm, 12 ms | ok, 1.030 mm, 9.3 ms |

**opencascade** passes 105 of 108.
- freeform_panel at 0.0125 mm: 0.605 mm off, 5.91 s
- freeform_panel at 0.05 mm: 0.586 mm off, 1.49 s
- freeform_panel at 0.1 mm: 0.602 mm off, 717 ms

**ogeom** passes 107 of 108.
- freeform_panel at 0.0125 mm: 0.096 mm off, 1.82 s

**solidcraft** passes 105 of 108.
- freeform_panel at 0.0125 mm: 9.495 mm off, 1.62 s
- freeform_panel at 0.05 mm: 4.235 mm off, 1.03 s
- freeform_panel at 0.1 mm: 4.249 mm off, 1.41 s

**solidcraft-cadmpeg** passes 105 of 108.
- freeform_panel at 0.0125 mm: 9.495 mm off, 1.07 s
- freeform_panel at 0.05 mm: 4.235 mm off, 465 ms
- freeform_panel at 0.1 mm: 4.249 mm off, 357 ms

**truck** passes 81 of 108.
- bowl_01 at 0.0125 mm: timed out at 60 s
- bowl_01 at 0.05 mm: 53.498 mm off, 5.04 s
- bowl_01 at 0.1 mm: 53.503 mm off, 4.37 s
- bowl_01 at 0.5 mm: 53.546 mm off, 19 ms
- freeform_panel at 0.0125 mm: timed out at 60 s
- freeform_panel at 0.05 mm: 12.172 mm off, 28.5 s
- freeform_panel at 0.1 mm: 12.172 mm off, 8.16 s
- freeform_panel at 0.5 mm: 12.172 mm off, 2.10 s
- sled_base at 0.0125 mm: 0.069 mm off, 291 ms
- sled_base at 0.1 mm: timed out at 60 s
- sled_base at 0.5 mm: 4.953 mm off, 142 ms
- cone_point at 0.0125 mm: outside the file by 0.3 mm on +Y, 30.000 mm off
- cone_point at 0.05 mm: outside the file by 0.3 mm on +Y, 30.000 mm off
- cone_point at 0.1 mm: outside the file by 0.2 mm on +Y, 30.000 mm off
- cone_point at 0.5 mm: 30.000 mm off, 13 ms
- cone_point_vertex at 0.0125 mm: outside the file by 0.3 mm on +Y, 30.000 mm off
- cone_point_vertex at 0.05 mm: outside the file by 0.3 mm on +Y, 30.000 mm off
- cone_point_vertex at 0.1 mm: outside the file by 0.2 mm on +Y, 30.000 mm off
- cone_point_vertex at 0.5 mm: short of the vertices by 29.5 mm on +Z, 30.000 mm off
- cylinder_placed at 0.0125 mm: outside the file by 40.0 mm on -X, 56.630 mm off
- cylinder_placed at 0.05 mm: outside the file by 39.9 mm on -X, 56.630 mm off
- cylinder_placed at 0.1 mm: outside the file by 39.8 mm on -X, 56.667 mm off
- cylinder_placed at 0.5 mm: outside the file by 39.5 mm on -X, 56.851 mm off
- cylinder_twice at 0.0125 mm: short of the vertices by 80.0 mm on +X, 80.555 mm off
- cylinder_twice at 0.05 mm: short of the vertices by 79.9 mm on +X, 80.595 mm off
- cylinder_twice at 0.1 mm: short of the vertices by 79.9 mm on +X, 80.623 mm off
- cylinder_twice at 0.5 mm: short of the vertices by 79.5 mm on +X, 80.623 mm off

**truck-master** passes 91 of 108.
- bowl_01 at 0.0125 mm: 10.000 mm off, 290 ms
- bowl_01 at 0.05 mm: 0.218 mm off, 20 ms
- bowl_01 at 0.1 mm: 0.416 mm off, 26 ms
- bowl_01 at 0.5 mm: 2.111 mm off, 22 ms
- freeform_panel at 0.0125 mm: 12.172 mm off, 15.9 s
- freeform_panel at 0.05 mm: 12.172 mm off, 2.53 s
- freeform_panel at 0.1 mm: 12.172 mm off, 1.25 s
- freeform_panel at 0.5 mm: 12.172 mm off, 217 ms
- sled_base at 0.05 mm: 0.818 mm off, 94 ms
- cone_point at 0.0125 mm: outside the file by 0.3 mm on +Y, 30.000 mm off
- cone_point at 0.05 mm: outside the file by 0.3 mm on +Y, 30.000 mm off
- cone_point at 0.1 mm: outside the file by 0.2 mm on +Y, 30.000 mm off
- cone_point at 0.5 mm: 30.000 mm off, 14 ms
- cone_point_vertex at 0.0125 mm: outside the file by 0.3 mm on +Y, 30.000 mm off
- cone_point_vertex at 0.05 mm: outside the file by 0.3 mm on +Y, 30.000 mm off
- cone_point_vertex at 0.1 mm: outside the file by 0.2 mm on +Y, 30.000 mm off
- cone_point_vertex at 0.5 mm: short of the vertices by 29.5 mm on +Z, 30.000 mm off

**brepkit** passes 50 of 108.
- bowl_01 at 0.0125 mm: could not read: read_step found no solid (it reads MANIFOLD_SOLID_BREP and BREP_WITH_VOIDS only)
- bowl_01 at 0.05 mm: could not read: read_step found no solid (it reads MANIFOLD_SOLID_BREP and BREP_WITH_VOIDS only)
- bowl_01 at 0.1 mm: could not read: read_step found no solid (it reads MANIFOLD_SOLID_BREP and BREP_WITH_VOIDS only)
- bowl_01 at 0.5 mm: could not read: read_step found no solid (it reads MANIFOLD_SOLID_BREP and BREP_WITH_VOIDS only)
- freeform_panel at 0.0125 mm: 14.374 mm off, 1.40 s
- freeform_panel at 0.05 mm: 14.374 mm off, 770 ms
- freeform_panel at 0.1 mm: 14.374 mm off, 510 ms
- freeform_panel at 0.5 mm: nothing of the mesh lies on the file's face #2114; a missing face is a hole in the part, 31.436 mm off
- sled_base at 0.0125 mm: 3.792 mm off, 63 ms
- sled_base at 0.05 mm: 4.149 mm off, 39 ms
- sled_base at 0.1 mm: 4.111 mm off, 33 ms
- sled_base at 0.5 mm: face 357 empty, 5.959 mm off
- cone_point at 0.0125 mm: 14.813 mm off, 9.5 ms
- cone_point at 0.05 mm: 14.813 mm off, 8.8 ms
- cone_point at 0.1 mm: face 1 empty, 30.000 mm off
- cone_point at 0.5 mm: face 1 empty, 30.000 mm off
- cone_point_vertex at 0.0125 mm: could not read: parse error: failed to create wire from edge loop #44: empty wire — at least one
- cone_point_vertex at 0.05 mm: could not read: parse error: failed to create wire from edge loop #44: empty wire — at least one
- cone_point_vertex at 0.1 mm: could not read: parse error: failed to create wire from edge loop #44: empty wire — at least one
- cone_point_vertex at 0.5 mm: could not read: parse error: failed to create wire from edge loop #44: empty wire — at least one
- cylinder at 0.0125 mm: 14.469 mm off, 11 ms
- cylinder at 0.05 mm: 14.469 mm off, 15 ms
- cylinder at 0.1 mm: 14.469 mm off, 13 ms
- cylinder at 0.5 mm: 14.470 mm off, 9.9 ms
- cylinder_inch at 0.0125 mm: outside the file by 15.4 mm on -Z, 25.400 mm off
- cylinder_inch at 0.05 mm: outside the file by 15.3 mm on -Z, 25.400 mm off
- cylinder_inch at 0.1 mm: outside the file by 15.3 mm on -Z, 25.400 mm off
- cylinder_inch at 0.5 mm: outside the file by 14.9 mm on -Z, 25.400 mm off
- cylinder_placed at 0.0125 mm: outside the file by 40.0 mm on -X, 56.957 mm off
- cylinder_placed at 0.05 mm: outside the file by 39.9 mm on -X, 56.948 mm off
- cylinder_placed at 0.1 mm: outside the file by 39.9 mm on -X, 57.025 mm off
- cylinder_placed at 0.5 mm: outside the file by 39.3 mm on -X, 56.947 mm off
- cylinder_twice at 0.0125 mm: short of the vertices by 80.0 mm on +X, 81.677 mm off
- cylinder_twice at 0.05 mm: short of the vertices by 79.9 mm on +X, 81.716 mm off
- cylinder_twice at 0.1 mm: short of the vertices by 79.9 mm on +X, 81.741 mm off
- cylinder_twice at 0.5 mm: short of the vertices by 79.7 mm on +X, 81.708 mm off
- dome_nurbs at 0.0125 mm: 3.906 mm off, 122 ms
- dome_nurbs at 0.05 mm: 3.907 mm off, 54 ms
- dome_nurbs at 0.1 mm: 3.913 mm off, 15 ms
- dome_nurbs at 0.5 mm: 3.938 mm off, 12 ms
- far_cylinder at 0.0125 mm: 14.469 mm off, 21 ms
- far_cylinder at 0.05 mm: 14.469 mm off, 16 ms
- far_cylinder at 0.1 mm: 14.469 mm off, 12 ms
- far_cylinder at 0.5 mm: 14.470 mm off, 19 ms
- sheet_disc at 0.0125 mm: 8.906 mm off, 52 ms
- sheet_disc at 0.05 mm: 8.906 mm off, 27 ms
- sheet_disc at 0.1 mm: 8.907 mm off, 18 ms
- sheet_disc at 0.5 mm: 8.920 mm off, 11 ms
- tiny_pin at 0.0125 mm: outside the file by 0.7 mm on -Z, 1.000 mm off
- tiny_pin at 0.05 mm: face 0 empty, 1000.000 mm off
- tiny_pin at 0.1 mm: face 0 empty, 1000.000 mm off
- tiny_pin at 0.5 mm: face 0 empty, 1000.000 mm off
- torus_ring_nurbs at 0.0125 mm: 0.132 mm off, 92 ms
- torus_ring_nurbs at 0.05 mm: 0.362 mm off, 30 ms
- torus_ring_nurbs at 0.1 mm: 0.630 mm off, 19 ms
- washer at 0.0125 mm: 1.000 mm off, 13 ms
- washer at 0.05 mm: 1.000 mm off, 11 ms
- washer at 0.1 mm: 1.000 mm off, 9.0 ms

## Speed and memory

Every run a reader passes is repeated, up to 5 times or for 10 s, and the median
taken. Time runs from starting the reader to its exit, CPU time is across all its
threads, reading and meshing are the reader's own account of them, and memory is
its peak resident memory.

Against opencascade, on the runs both pass: each figure is the reader's divided by
opencascade's, averaged geometrically, so 0.5× is twice as fast, or half the memory.

| reader | runs both pass | time | CPU time | reading | meshing | peak memory | triangles |
|---|---|---|---|---|---|---|---|
| ogeom | 105 | 0.29× | – | 0.28× | 0.16× | – | 0.96× |
| solidcraft | 105 | 0.98× | – | 2.5× | 0.35× | – | 1.5× |
| solidcraft-cadmpeg | 105 | 0.53× | – | 0.72× | 0.38× | – | 1.5× |
| truck | 81 | 0.25× | – | 0.14× | 0.11× | – | 0.70× |
| truck-master | 91 | 0.27× | – | 0.16× | 0.12× | – | 0.64× |
| brepkit | 50 | 0.16× | – | 0.018× | 0.15× | – | 0.87× |

Every run that passes: the time, the reader's own reading and meshing, peak memory,
and triangles.

| part | tolerance mm | opencascade | ogeom | solidcraft | solidcraft-cadmpeg | truck | truck-master | brepkit |
|---|---|---|---|---|---|---|---|---|
| bowl_01 | 0.0125 | 10.4 s (read 15 ms, mesh 10.4 s), 178,896 triangles | 257 ms (read 2.4 ms, mesh 230 ms), 83,470 triangles | 305 ms (read 115 ms, mesh 180 ms), 79,388 triangles | 227 ms (read 36 ms, mesh 178 ms), 79,416 triangles | – | – | – |
| bowl_01 | 0.05 | 486 ms (read 17 ms, mesh 454 ms), 13,200 triangles | 68 ms (read 1.8 ms, mesh 57 ms), 21,262 triangles | 326 ms (read 223 ms, mesh 96 ms), 20,902 triangles | 110 ms (read 41 ms, mesh 60 ms), 20,896 triangles | – | – | – |
| bowl_01 | 0.1 | 626 ms (read 11 ms, mesh 597 ms), 22,838 triangles | 41 ms (read 1.7 ms, mesh 28 ms), 10,766 triangles | 154 ms (read 117 ms, mesh 27 ms), 8,110 triangles | 74 ms (read 35 ms, mesh 28 ms), 8,104 triangles | – | – | – |
| bowl_01 | 0.5 | 129 ms (read 19 ms, mesh 91 ms), 3,332 triangles | 26 ms (read 3.0 ms, mesh 7.3 ms), 1,806 triangles | 259 ms (read 221 ms, mesh 20 ms), 1,972 triangles | 105 ms (read 69 ms, mesh 20 ms), 1,970 triangles | – | – | – |
| door_handle_guide | 0.0125 | 229 ms (read 127 ms, mesh 80 ms), 1,948 triangles | 45 ms (read 23 ms, mesh 8.0 ms), 2,004 triangles | 314 ms (read 276 ms, mesh 23 ms), 2,472 triangles | 139 ms (read 99 ms, mesh 24 ms), 2,472 triangles | 45 ms (read 27 ms, mesh 3.4 ms), 1,152 triangles | 45 ms (read 27 ms, mesh 3.5 ms), 1,152 triangles | 23 ms (read 2.6 ms, mesh 6.8 ms), 1,202 triangles |
| door_handle_guide | 0.05 | 208 ms (read 129 ms, mesh 57 ms), 960 triangles | 42 ms (read 23 ms, mesh 5.6 ms), 1,012 triangles | 296 ms (read 261 ms, mesh 17 ms), 1,306 triangles | 116 ms (read 84 ms, mesh 17 ms), 1,306 triangles | 32 ms (read 18 ms, mesh 2.2 ms), 696 triangles | 37 ms (read 23 ms, mesh 2.0 ms), 696 triangles | 16 ms (read 2.0 ms, mesh 3.7 ms), 742 triangles |
| door_handle_guide | 0.1 | 175 ms (read 107 ms, mesh 48 ms), 956 triangles | 39 ms (read 22 ms, mesh 4.6 ms), 644 triangles | 222 ms (read 194 ms, mesh 14 ms), 894 triangles | 78 ms (read 56 ms, mesh 12 ms), 894 triangles | 26 ms (read 16 ms, mesh 1.6 ms), 568 triangles | 25 ms (read 15 ms, mesh 1.5 ms), 568 triangles | 13 ms (read 1.4 ms, mesh 2.8 ms), 734 triangles |
| door_handle_guide | 0.5 | 118 ms (read 72 ms, mesh 31 ms), 956 triangles | 32 ms (read 18 ms, mesh 4.5 ms), 644 triangles | 162 ms (read 139 ms, mesh 9.7 ms), 546 triangles | 77 ms (read 53 ms, mesh 10 ms), 546 triangles | 24 ms (read 14 ms, mesh 1.2 ms), 396 triangles | 24 ms (read 15 ms, mesh 1.2 ms), 396 triangles | 11 ms (read 1.3 ms, mesh 2.8 ms), 734 triangles |
| freeform_panel | 0.0125 | – | – | – | – | – | – | – |
| freeform_panel | 0.05 | – | 1.17 s (read 173 ms, mesh 954 ms), 24,721 triangles | – | – | – | – | – |
| freeform_panel | 0.1 | – | 513 ms (read 134 ms, mesh 340 ms), 13,495 triangles | – | – | – | – | – |
| freeform_panel | 0.5 | 336 ms (read 192 ms, mesh 126 ms), 2,566 triangles | 248 ms (read 153 ms, mesh 101 ms), 3,753 triangles | 1.23 s (read 1.15 s, mesh 85 ms), 4,052 triangles | 450 ms (read 334 ms, mesh 107 ms), 4,052 triangles | – | – | – |
| hinge_jig | 0.0125 | 69 ms (read 42 ms, mesh 12 ms), 74 triangles | 19 ms (read 7.8 ms, mesh 2.5 ms), 74 triangles | 50 ms (read 37 ms, mesh 2.6 ms), 74 triangles | 35 ms (read 21 ms, mesh 2.8 ms), 74 triangles | 18 ms (read 9.5 ms, mesh 0.5 ms), 74 triangles | 18 ms (read 9.1 ms, mesh 0.6 ms), 74 triangles | 8.8 ms (read 0.9 ms, mesh 0.8 ms), 74 triangles |
| hinge_jig | 0.05 | 55 ms (read 30 ms, mesh 11 ms), 74 triangles | 18 ms (read 7.5 ms, mesh 2.2 ms), 74 triangles | 48 ms (read 35 ms, mesh 2.5 ms), 74 triangles | 32 ms (read 20 ms, mesh 2.7 ms), 74 triangles | 17 ms (read 8.9 ms, mesh 0.5 ms), 74 triangles | 18 ms (read 9.4 ms, mesh 0.6 ms), 74 triangles | 10 ms (read 0.9 ms, mesh 0.8 ms), 74 triangles |
| hinge_jig | 0.1 | 56 ms (read 31 ms, mesh 12 ms), 74 triangles | 16 ms (read 6.5 ms, mesh 2.0 ms), 74 triangles | 46 ms (read 35 ms, mesh 2.5 ms), 74 triangles | 24 ms (read 14 ms, mesh 1.7 ms), 74 triangles | 13 ms (read 6.5 ms, mesh 0.4 ms), 74 triangles | 15 ms (read 6.4 ms, mesh 0.5 ms), 74 triangles | 7.5 ms (read 0.6 ms, mesh 0.6 ms), 74 triangles |
| hinge_jig | 0.5 | 63 ms (read 38 ms, mesh 11 ms), 74 triangles | 17 ms (read 7.5 ms, mesh 2.5 ms), 74 triangles | 32 ms (read 24 ms, mesh 1.6 ms), 74 triangles | 24 ms (read 14 ms, mesh 1.8 ms), 74 triangles | 14 ms (read 6.0 ms, mesh 0.5 ms), 74 triangles | 18 ms (read 8.9 ms, mesh 0.6 ms), 74 triangles | 9.1 ms (read 0.9 ms, mesh 0.8 ms), 74 triangles |
| lego_3_pins | 0.0125 | 648 ms (read 155 ms, mesh 478 ms), 27,592 triangles | 113 ms (read 48 ms, mesh 46 ms), 25,092 triangles | 720 ms (read 571 ms, mesh 131 ms), 27,300 triangles | 307 ms (read 156 ms, mesh 138 ms), 27,300 triangles | 79 ms (read 33 ms, mesh 35 ms), 13,348 triangles | 82 ms (read 34 ms, mesh 38 ms), 13,348 triangles | 51 ms (read 2.9 ms, mesh 38 ms), 13,930 triangles |
| lego_3_pins | 0.05 | 379 ms (read 156 ms, mesh 208 ms), 11,786 triangles | 82 ms (read 50 ms, mesh 22 ms), 8,012 triangles | 672 ms (read 574 ms, mesh 83 ms), 12,018 triangles | 250 ms (read 153 ms, mesh 84 ms), 12,018 triangles | 65 ms (read 34 ms, mesh 19 ms), 6,814 triangles | 63 ms (read 34 ms, mesh 18 ms), 6,814 triangles | 35 ms (read 2.8 ms, mesh 23 ms), 7,126 triangles |
| lego_3_pins | 0.1 | 326 ms (read 158 ms, mesh 152 ms), 8,570 triangles | 79 ms (read 49 ms, mesh 19 ms), 7,620 triangles | 659 ms (read 571 ms, mesh 75 ms), 10,548 triangles | 245 ms (read 153 ms, mesh 78 ms), 10,548 triangles | 56 ms (read 32 ms, mesh 10 ms), 4,962 triangles | 56 ms (read 33 ms, mesh 12 ms), 4,962 triangles | 31 ms (read 2.7 ms, mesh 20 ms), 5,344 triangles |
| lego_3_pins | 0.5 | 304 ms (read 154 ms, mesh 134 ms), 6,680 triangles | 72 ms (read 49 ms, mesh 13 ms), 4,116 triangles | 634 ms (read 571 ms, mesh 49 ms), 3,928 triangles | 225 ms (read 161 ms, mesh 53 ms), 3,928 triangles | 49 ms (read 34 ms, mesh 6.2 ms), 2,374 triangles | 55 ms (read 35 ms, mesh 4.8 ms), 2,374 triangles | 32 ms (read 3.2 ms, mesh 20 ms), 4,696 triangles |
| lego_4x2_01 | 0.0125 | 381 ms (read 94 ms, mesh 259 ms), 9,064 triangles | 55 ms (read 21 ms, mesh 19 ms), 8,196 triangles | 433 ms (read 359 ms, mesh 44 ms), 7,508 triangles | 114 ms (read 60 ms, mesh 43 ms), 7,508 triangles | 36 ms (read 12 ms, mesh 14 ms), 4,356 triangles | 35 ms (read 13 ms, mesh 12 ms), 4,356 triangles | 25 ms (read 1.2 ms, mesh 14 ms), 4,550 triangles |
| lego_4x2_01 | 0.05 | 142 ms (read 57 ms, mesh 71 ms), 3,862 triangles | 34 ms (read 17 ms, mesh 8.4 ms), 2,588 triangles | 236 ms (read 201 ms, mesh 26 ms), 3,558 triangles | 94 ms (read 54 ms, mesh 28 ms), 3,558 triangles | 27 ms (read 12 ms, mesh 6.6 ms), 2,226 triangles | 27 ms (read 12 ms, mesh 6.2 ms), 2,226 triangles | 20 ms (read 1.2 ms, mesh 8.2 ms), 2,330 triangles |
| lego_4x2_01 | 0.1 | 125 ms (read 56 ms, mesh 53 ms), 2,790 triangles | 35 ms (read 17 ms, mesh 8.3 ms), 2,500 triangles | 423 ms (read 375 ms, mesh 31 ms), 3,366 triangles | 143 ms (read 95 ms, mesh 32 ms), 3,366 triangles | 36 ms (read 20 ms, mesh 4.2 ms), 1,622 triangles | 39 ms (read 20 ms, mesh 4.0 ms), 1,622 triangles | 26 ms (read 2.0 ms, mesh 10 ms), 1,736 triangles |
| lego_4x2_01 | 0.5 | 194 ms (read 95 ms, mesh 77 ms), 2,160 triangles | 43 ms (read 20 ms, mesh 6.5 ms), 1,332 triangles | 421 ms (read 379 ms, mesh 23 ms), 1,248 triangles | 135 ms (read 94 ms, mesh 22 ms), 1,248 triangles | 35 ms (read 20 ms, mesh 2.2 ms), 778 triangles | 36 ms (read 20 ms, mesh 2.2 ms), 778 triangles | 25 ms (read 2.0 ms, mesh 9.7 ms), 1,520 triangles |
| rail_guide | 0.0125 | 394 ms (read 168 ms, mesh 201 ms), 6,484 triangles | 58 ms (read 31 ms, mesh 14 ms), 5,576 triangles | 423 ms (read 367 ms, mesh 41 ms), 5,046 triangles | 178 ms (read 123 ms, mesh 37 ms), 5,046 triangles | 56 ms (read 38 ms, mesh 6.8 ms), 2,596 triangles | 45 ms (read 27 ms, mesh 6.6 ms), 2,596 triangles | 24 ms (read 3.5 ms, mesh 9.9 ms), 2,948 triangles |
| rail_guide | 0.05 | 210 ms (read 118 ms, mesh 82 ms), 2,884 triangles | 48 ms (read 29 ms, mesh 7.7 ms), 2,576 triangles | 370 ms (read 330 ms, mesh 26 ms), 2,550 triangles | 159 ms (read 119 ms, mesh 26 ms), 2,550 triangles | 46 ms (read 32 ms, mesh 4.1 ms), 1,404 triangles | 48 ms (read 32 ms, mesh 3.7 ms), 1,404 triangles | 19 ms (read 2.8 ms, mesh 6.1 ms), 1,604 triangles |
| rail_guide | 0.1 | 232 ms (read 136 ms, mesh 79 ms), 2,412 triangles | 48 ms (read 30 ms, mesh 6.9 ms), 1,616 triangles | 375 ms (read 335 ms, mesh 24 ms), 1,752 triangles | 171 ms (read 130 ms, mesh 23 ms), 1,752 triangles | 38 ms (read 26 ms, mesh 3.0 ms), 1,100 triangles | 34 ms (read 21 ms, mesh 2.8 ms), 1,100 triangles | 18 ms (read 2.0 ms, mesh 4.7 ms), 1,492 triangles |
| rail_guide | 0.5 | 176 ms (read 103 ms, mesh 58 ms), 2,244 triangles | 44 ms (read 26 ms, mesh 6.5 ms), 1,284 triangles | 297 ms (read 262 ms, mesh 17 ms), 770 triangles | 127 ms (read 99 ms, mesh 18 ms), 770 triangles | 42 ms (read 33 ms, mesh 1.6 ms), 652 triangles | 30 ms (read 21 ms, mesh 1.6 ms), 652 triangles | 14 ms (read 2.0 ms, mesh 5.0 ms), 1,492 triangles |
| sled_base | 0.0125 | 934 ms (read 311 ms, mesh 610 ms), 33,824 triangles | 141 ms (read 77 ms, mesh 51 ms), 25,878 triangles | 932 ms (read 799 ms, mesh 124 ms), 27,872 triangles | 470 ms (read 326 ms, mesh 136 ms), 27,872 triangles | – | 151 ms (read 62 ms, mesh 74 ms), 30,981 triangles | – |
| sled_base | 0.05 | 1.04 s (read 564 ms, mesh 448 ms), 12,750 triangles | 141 ms (read 98 ms, mesh 25 ms), 8,454 triangles | 1.18 s (read 1.08 s, mesh 85 ms), 11,410 triangles | 387 ms (read 290 ms, mesh 84 ms), 11,410 triangles | 129 ms (read 61 ms, mesh 57 ms), 22,127 triangles | – | – |
| sled_base | 0.1 | 539 ms (read 311 ms, mesh 214 ms), 9,320 triangles | 123 ms (read 90 ms, mesh 20 ms), 5,998 triangles | 1.33 s (read 1.23 s, mesh 88 ms), 8,020 triangles | 543 ms (read 452 ms, mesh 77 ms), 8,020 triangles | – | 84 ms (read 61 ms, mesh 11 ms), 5,210 triangles | – |
| sled_base | 0.5 | 591 ms (read 345 ms, mesh 219 ms), 7,968 triangles | 161 ms (read 117 ms, mesh 31 ms), 4,718 triangles | 1.46 s (read 1.37 s, mesh 73 ms), 3,238 triangles | 565 ms (read 489 ms, mesh 71 ms), 3,238 triangles | – | 132 ms (read 107 ms, mesh 8.3 ms), 2,194 triangles | – |
| cone_point | 0.0125 | 47 ms (read 6.0 ms, mesh 26 ms), 1,563 triangles | 12 ms (read 1.6 ms, mesh 2.9 ms), 965 triangles | 34 ms (read 14 ms, mesh 8.0 ms), 3,162 triangles | 22 ms (read 3.6 ms, mesh 8.4 ms), 3,162 triangles | – | – | – |
| cone_point | 0.05 | 25 ms (read 5.8 ms, mesh 6.8 ms), 473 triangles | 11 ms (read 1.4 ms, mesh 1.2 ms), 443 triangles | 31 ms (read 13 ms, mesh 5.3 ms), 1,570 triangles | 20 ms (read 3.5 ms, mesh 5.5 ms), 1,570 triangles | – | – | – |
| cone_point | 0.1 | 21 ms (read 5.8 ms, mesh 4.0 ms), 293 triangles | 15 ms (read 1.6 ms, mesh 0.9 ms), 163 triangles | 28 ms (read 13 ms, mesh 4.8 ms), 1,040 triangles | 19 ms (read 3.6 ms, mesh 5.1 ms), 1,040 triangles | – | – | – |
| cone_point | 0.5 | 20 ms (read 5.9 ms, mesh 2.2 ms), 129 triangles | 12 ms (read 1.6 ms, mesh 1.2 ms), 91 triangles | 27 ms (read 13 ms, mesh 4.0 ms), 720 triangles | 18 ms (read 3.6 ms, mesh 4.3 ms), 720 triangles | – | – | – |
| cone_point_vertex | 0.0125 | 45 ms (read 6.0 ms, mesh 26 ms), 1,563 triangles | 12 ms (read 1.5 ms, mesh 2.7 ms), 965 triangles | 32 ms (read 13 ms, mesh 7.9 ms), 3,162 triangles | 23 ms (read 3.7 ms, mesh 8.1 ms), 3,162 triangles | – | – | – |
| cone_point_vertex | 0.05 | 27 ms (read 5.8 ms, mesh 6.7 ms), 473 triangles | 9.2 ms (read 1.4 ms, mesh 1.2 ms), 443 triangles | 30 ms (read 14 ms, mesh 5.3 ms), 1,570 triangles | 20 ms (read 3.6 ms, mesh 5.8 ms), 1,570 triangles | – | – | – |
| cone_point_vertex | 0.1 | 22 ms (read 5.8 ms, mesh 4.1 ms), 293 triangles | 14 ms (read 3.3 ms, mesh 0.9 ms), 163 triangles | 28 ms (read 13 ms, mesh 4.8 ms), 1,040 triangles | 20 ms (read 3.6 ms, mesh 4.9 ms), 1,040 triangles | – | – | – |
| cone_point_vertex | 0.5 | 22 ms (read 5.8 ms, mesh 2.1 ms), 129 triangles | 18 ms (read 1.7 ms, mesh 1.8 ms), 91 triangles | 28 ms (read 13 ms, mesh 4.0 ms), 720 triangles | 18 ms (read 3.8 ms, mesh 4.3 ms), 720 triangles | – | – | – |
| cylinder | 0.0125 | 24 ms (read 6.3 ms, mesh 6.7 ms), 352 triangles | 11 ms (read 1.9 ms, mesh 1.3 ms), 378 triangles | 31 ms (read 12 ms, mesh 7.7 ms), 3,444 triangles | 23 ms (read 4.0 ms, mesh 8.1 ms), 3,444 triangles | 9.2 ms (read 0.8 ms, mesh 1.1 ms), 248 triangles | 10 ms (read 1.0 ms, mesh 1.0 ms), 248 triangles | – |
| cylinder | 0.05 | 24 ms (read 6.3 ms, mesh 3.6 ms), 176 triangles | 12 ms (read 1.7 ms, mesh 1.0 ms), 186 triangles | 26 ms (read 12 ms, mesh 3.3 ms), 932 triangles | 18 ms (read 4.0 ms, mesh 3.4 ms), 932 triangles | 9.1 ms (read 0.9 ms, mesh 0.6 ms), 124 triangles | 11 ms (read 0.9 ms, mesh 0.7 ms), 124 triangles | – |
| cylinder | 0.1 | 20 ms (read 6.2 ms, mesh 2.5 ms), 124 triangles | 11 ms (read 1.6 ms, mesh 0.8 ms), 186 triangles | 27 ms (read 12 ms, mesh 2.3 ms), 480 triangles | 19 ms (read 3.9 ms, mesh 2.6 ms), 480 triangles | 8.5 ms (read 0.9 ms, mesh 0.6 ms), 88 triangles | 12 ms (read 0.9 ms, mesh 2.2 ms), 88 triangles | – |
| cylinder | 0.5 | 21 ms (read 6.2 ms, mesh 2.2 ms), 100 triangles | 12 ms (read 1.8 ms, mesh 0.8 ms), 90 triangles | 24 ms (read 12 ms, mesh 1.4 ms), 160 triangles | 17 ms (read 3.9 ms, mesh 1.6 ms), 160 triangles | 7.4 ms (read 0.8 ms, mesh 0.4 ms), 36 triangles | 10 ms (read 0.8 ms, mesh 0.4 ms), 36 triangles | – |
| cylinder_inch | 0.0125 | 24 ms (read 6.0 ms, mesh 6.7 ms), 352 triangles | 15 ms (read 1.9 ms, mesh 1.5 ms), 378 triangles | 31 ms (read 12 ms, mesh 7.6 ms), 3,444 triangles | 23 ms (read 4.0 ms, mesh 7.9 ms), 3,444 triangles | 9.2 ms (read 0.9 ms, mesh 1.1 ms), 248 triangles | 9.2 ms (read 0.9 ms, mesh 1.1 ms), 248 triangles | – |
| cylinder_inch | 0.05 | 21 ms (read 6.2 ms, mesh 3.5 ms), 176 triangles | 9.6 ms (read 1.7 ms, mesh 0.8 ms), 186 triangles | 25 ms (read 12 ms, mesh 3.4 ms), 932 triangles | 18 ms (read 3.9 ms, mesh 3.5 ms), 932 triangles | 9.0 ms (read 0.8 ms, mesh 0.7 ms), 124 triangles | 11 ms (read 0.9 ms, mesh 0.6 ms), 124 triangles | – |
| cylinder_inch | 0.1 | 22 ms (read 6.1 ms, mesh 2.6 ms), 124 triangles | 9.3 ms (read 1.7 ms, mesh 0.8 ms), 186 triangles | 23 ms (read 12 ms, mesh 2.3 ms), 480 triangles | 15 ms (read 4.0 ms, mesh 2.5 ms), 480 triangles | 9.0 ms (read 0.8 ms, mesh 0.5 ms), 88 triangles | 11 ms (read 1.0 ms, mesh 0.6 ms), 88 triangles | – |
| cylinder_inch | 0.5 | 21 ms (read 6.2 ms, mesh 2.2 ms), 100 triangles | 11 ms (read 1.7 ms, mesh 0.7 ms), 90 triangles | 22 ms (read 11 ms, mesh 1.4 ms), 160 triangles | 13 ms (read 3.8 ms, mesh 1.5 ms), 160 triangles | 8.8 ms (read 0.8 ms, mesh 0.4 ms), 36 triangles | 10 ms (read 0.9 ms, mesh 1.1 ms), 36 triangles | – |
| cylinder_nurbs | 0.0125 | 38 ms (read 10.0 ms, mesh 15 ms), 372 triangles | 18 ms (read 3.1 ms, mesh 6.2 ms), 2,092 triangles | 32 ms (read 16 ms, mesh 7.7 ms), 3,432 triangles | 26 ms (read 8.9 ms, mesh 7.9 ms), 3,444 triangles | 99 ms (read 2.0 ms, mesh 82 ms), 24,508 triangles | 48 ms (read 1.6 ms, mesh 33 ms), 15,008 triangles | 20 ms (read 0.4 ms, mesh 5.9 ms), 322 triangles |
| cylinder_nurbs | 0.05 | 39 ms (read 13 ms, mesh 6.3 ms), 184 triangles | 17 ms (read 4.0 ms, mesh 2.7 ms), 660 triangles | 43 ms (read 24 ms, mesh 3.7 ms), 932 triangles | 25 ms (read 9.8 ms, mesh 3.8 ms), 932 triangles | 24 ms (read 1.3 ms, mesh 14 ms), 6,104 triangles | 24 ms (read 2.0 ms, mesh 8.2 ms), 3,098 triangles | 16 ms (read 0.4 ms, mesh 3.7 ms), 178 triangles |
| cylinder_nurbs | 0.1 | 30 ms (read 12 ms, mesh 4.1 ms), 132 triangles | 13 ms (read 3.6 ms, mesh 1.6 ms), 312 triangles | 31 ms (read 17 ms, mesh 2.6 ms), 608 triangles | 22 ms (read 8.8 ms, mesh 3.0 ms), 608 triangles | 17 ms (read 1.3 ms, mesh 5.0 ms), 2,046 triangles | 16 ms (read 1.5 ms, mesh 4.1 ms), 2,046 triangles | 13 ms (read 0.2 ms, mesh 2.7 ms), 178 triangles |
| cylinder_nurbs | 0.5 | 32 ms (read 13 ms, mesh 3.7 ms), 120 triangles | 13 ms (read 3.7 ms, mesh 1.0 ms), 92 triangles | 44 ms (read 29 ms, mesh 2.6 ms), 160 triangles | 34 ms (read 16 ms, mesh 3.0 ms), 160 triangles | 13 ms (read 1.4 ms, mesh 2.1 ms), 510 triangles | 14 ms (read 1.5 ms, mesh 1.6 ms), 510 triangles | 10 ms (read 0.2 ms, mesh 2.1 ms), 178 triangles |
| cylinder_placed | 0.0125 | 29 ms (read 6.8 ms, mesh 6.9 ms), 352 triangles | 16 ms (read 4.2 ms, mesh 1.6 ms), 378 triangles | 32 ms (read 12 ms, mesh 7.6 ms), 3,444 triangles | 23 ms (read 4.0 ms, mesh 7.8 ms), 3,444 triangles | – | 12 ms (read 1.0 ms, mesh 1.0 ms), 248 triangles | – |
| cylinder_placed | 0.05 | 22 ms (read 6.3 ms, mesh 3.7 ms), 176 triangles | 11 ms (read 1.7 ms, mesh 1.0 ms), 186 triangles | 28 ms (read 12 ms, mesh 3.2 ms), 932 triangles | 17 ms (read 4.1 ms, mesh 3.5 ms), 932 triangles | – | 11 ms (read 1.0 ms, mesh 0.7 ms), 124 triangles | – |
| cylinder_placed | 0.1 | 21 ms (read 6.2 ms, mesh 2.6 ms), 124 triangles | 13 ms (read 3.8 ms, mesh 0.8 ms), 186 triangles | 25 ms (read 14 ms, mesh 2.3 ms), 480 triangles | 16 ms (read 3.9 ms, mesh 2.6 ms), 480 triangles | – | 9.4 ms (read 1.0 ms, mesh 0.5 ms), 88 triangles | – |
| cylinder_placed | 0.5 | 23 ms (read 6.8 ms, mesh 2.4 ms), 100 triangles | 13 ms (read 1.8 ms, mesh 0.7 ms), 90 triangles | 25 ms (read 14 ms, mesh 1.5 ms), 160 triangles | 15 ms (read 4.1 ms, mesh 1.6 ms), 160 triangles | – | 11 ms (read 1.0 ms, mesh 0.4 ms), 36 triangles | – |
| cylinder_seam | 0.0125 | 24 ms (read 6.0 ms, mesh 6.6 ms), 352 triangles | 10 ms (read 1.7 ms, mesh 1.1 ms), 252 triangles | 28 ms (read 11 ms, mesh 7.5 ms), 3,444 triangles | 22 ms (read 3.9 ms, mesh 7.8 ms), 3,444 triangles | 8.5 ms (read 0.9 ms, mesh 0.9 ms), 248 triangles | 10 ms (read 0.9 ms, mesh 1.0 ms), 248 triangles | 8.6 ms (read 0.1 ms, mesh 1.4 ms), 248 triangles |
| cylinder_seam | 0.05 | 22 ms (read 5.8 ms, mesh 3.5 ms), 176 triangles | 9.2 ms (read 1.6 ms, mesh 0.8 ms), 124 triangles | 23 ms (read 11 ms, mesh 3.2 ms), 932 triangles | 18 ms (read 3.8 ms, mesh 3.5 ms), 932 triangles | 9.8 ms (read 1.0 ms, mesh 0.7 ms), 124 triangles | 11 ms (read 0.9 ms, mesh 0.7 ms), 124 triangles | 8.8 ms (read 0.2 ms, mesh 1.0 ms), 124 triangles |
| cylinder_seam | 0.1 | 21 ms (read 5.8 ms, mesh 2.5 ms), 124 triangles | 9.8 ms (read 1.7 ms, mesh 1.1 ms), 124 triangles | 23 ms (read 11 ms, mesh 2.3 ms), 480 triangles | 15 ms (read 3.8 ms, mesh 2.5 ms), 480 triangles | 8.4 ms (read 0.8 ms, mesh 0.5 ms), 88 triangles | 11 ms (read 0.9 ms, mesh 0.5 ms), 88 triangles | 10 ms (read 0.2 ms, mesh 0.9 ms), 88 triangles |
| cylinder_seam | 0.5 | 23 ms (read 5.8 ms, mesh 2.2 ms), 100 triangles | 13 ms (read 4.1 ms, mesh 0.6 ms), 60 triangles | 23 ms (read 12 ms, mesh 1.4 ms), 160 triangles | 14 ms (read 3.7 ms, mesh 1.6 ms), 160 triangles | 10 ms (read 0.8 ms, mesh 0.4 ms), 36 triangles | 7.3 ms (read 0.9 ms, mesh 0.4 ms), 36 triangles | 8.5 ms (read 0.2 ms, mesh 0.8 ms), 68 triangles |
| cylinder_twice | 0.0125 | 25 ms (read 6.1 ms, mesh 6.8 ms), 704 triangles | 12 ms (read 1.6 ms, mesh 2.3 ms), 756 triangles | 29 ms (read 11 ms, mesh 7.9 ms), 6,888 triangles | 30 ms (read 4.0 ms, mesh 15 ms), 6,888 triangles | – | 9.7 ms (read 1.0 ms, mesh 1.5 ms), 496 triangles | – |
| cylinder_twice | 0.05 | 21 ms (read 6.1 ms, mesh 3.6 ms), 352 triangles | 12 ms (read 1.7 ms, mesh 1.5 ms), 372 triangles | 23 ms (read 11 ms, mesh 3.2 ms), 1,864 triangles | 23 ms (read 4.0 ms, mesh 6.8 ms), 1,864 triangles | – | 12 ms (read 1.1 ms, mesh 1.1 ms), 248 triangles | – |
| cylinder_twice | 0.1 | 21 ms (read 6.2 ms, mesh 2.7 ms), 248 triangles | 15 ms (read 1.6 ms, mesh 1.6 ms), 372 triangles | 21 ms (read 11 ms, mesh 2.3 ms), 960 triangles | 18 ms (read 3.8 ms, mesh 4.6 ms), 960 triangles | – | 10.0 ms (read 1.1 ms, mesh 0.7 ms), 176 triangles | – |
| cylinder_twice | 0.5 | 20 ms (read 6.2 ms, mesh 2.3 ms), 200 triangles | 10 ms (read 1.6 ms, mesh 1.1 ms), 180 triangles | 23 ms (read 11 ms, mesh 1.4 ms), 320 triangles | 16 ms (read 3.9 ms, mesh 2.8 ms), 320 triangles | – | 13 ms (read 1.1 ms, mesh 2.2 ms), 72 triangles | – |
| dome | 0.0125 | 177 ms (read 6.4 ms, mesh 156 ms), 8,157 triangles | 47 ms (read 1.7 ms, mesh 35 ms), 13,449 triangles | 46 ms (read 17 ms, mesh 18 ms), 8,314 triangles | 35 ms (read 4.1 ms, mesh 19 ms), 8,314 triangles | 16 ms (read 0.8 ms, mesh 6.0 ms), 4,111 triangles | 16 ms (read 0.8 ms, mesh 5.8 ms), 4,111 triangles | 70 ms (read 0.2 ms, mesh 60 ms), 31,344 triangles |
| dome | 0.05 | 43 ms (read 5.7 ms, mesh 24 ms), 2,061 triangles | 17 ms (read 1.5 ms, mesh 7.1 ms), 3,391 triangles | 34 ms (read 17 ms, mesh 6.3 ms), 2,094 triangles | 34 ms (read 6.3 ms, mesh 12 ms), 2,094 triangles | 16 ms (read 1.2 ms, mesh 2.5 ms), 1,087 triangles | 16 ms (read 1.3 ms, mesh 2.4 ms), 1,087 triangles | 34 ms (read 0.2 ms, mesh 22 ms), 7,860 triangles |
| dome | 0.1 | 49 ms (read 9.9 ms, mesh 19 ms), 1,091 triangles | 19 ms (read 2.3 ms, mesh 4.1 ms), 1,023 triangles | 57 ms (read 32 ms, mesh 9.4 ms), 1,426 triangles | 32 ms (read 6.3 ms, mesh 9.8 ms), 1,426 triangles | 15 ms (read 1.2 ms, mesh 1.6 ms), 511 triangles | 16 ms (read 1.3 ms, mesh 1.6 ms), 511 triangles | 24 ms (read 0.3 ms, mesh 11 ms), 3,948 triangles |
| dome | 0.5 | 38 ms (read 10 ms, mesh 5.5 ms), 269 triangles | 18 ms (read 2.4 ms, mesh 1.6 ms), 361 triangles | 38 ms (read 22 ms, mesh 2.6 ms), 224 triangles | 19 ms (read 4.9 ms, mesh 2.1 ms), 224 triangles | 9.2 ms (read 0.7 ms, mesh 0.6 ms), 119 triangles | 8.9 ms (read 0.9 ms, mesh 0.5 ms), 119 triangles | 9.1 ms (read 0.2 ms, mesh 1.7 ms), 744 triangles |
| dome_nurbs | 0.0125 | 578 ms (read 8.9 ms, mesh 554 ms), 20,385 triangles | 83 ms (read 3.2 ms, mesh 68 ms), 13,377 triangles | 60 ms (read 24 ms, mesh 23 ms), 8,316 triangles | 58 ms (read 9.7 ms, mesh 35 ms), 8,314 triangles | 74 ms (read 1.2 ms, mesh 61 ms), 26,987 triangles | 43 ms (read 1.2 ms, mesh 31 ms), 16,827 triangles | – |
| dome_nurbs | 0.05 | 224 ms (read 16 ms, mesh 190 ms), 4,925 triangles | 45 ms (read 6.0 ms, mesh 25 ms), 3,375 triangles | 68 ms (read 40 ms, mesh 12 ms), 2,096 triangles | 38 ms (read 10 ms, mesh 12 ms), 2,094 triangles | 39 ms (read 1.8 ms, mesh 22 ms), 6,709 triangles | 28 ms (read 1.9 ms, mesh 11 ms), 4,189 triangles | – |
| dome_nurbs | 0.1 | 128 ms (read 18 ms, mesh 91 ms), 2,467 triangles | 20 ms (read 4.0 ms, mesh 7.1 ms), 1,631 triangles | 37 ms (read 21 ms, mesh 4.7 ms), 1,426 triangles | 21 ms (read 5.4 ms, mesh 5.0 ms), 1,426 triangles | 19 ms (read 1.0 ms, mesh 8.8 ms), 4,295 triangles | 16 ms (read 1.2 ms, mesh 5.4 ms), 3,388 triangles | – |
| dome_nurbs | 0.5 | 31 ms (read 8.9 ms, mesh 10 ms), 565 triangles | 11 ms (read 2.9 ms, mesh 1.4 ms), 357 triangles | 32 ms (read 21 ms, mesh 1.6 ms), 224 triangles | 17 ms (read 5.3 ms, mesh 1.8 ms), 224 triangles | 9.9 ms (read 1.0 ms, mesh 1.4 ms), 427 triangles | 9.9 ms (read 1.2 ms, mesh 1.1 ms), 277 triangles | – |
| far_cylinder | 0.0125 | 26 ms (read 6.3 ms, mesh 8.5 ms), 352 triangles | 16 ms (read 3.7 ms, mesh 1.4 ms), 378 triangles | 61 ms (read 42 ms, mesh 7.6 ms), 3,436 triangles | 33 ms (read 5.6 ms, mesh 11 ms), 3,436 triangles | 16 ms (read 1.2 ms, mesh 0.9 ms), 248 triangles | 21 ms (read 1.4 ms, mesh 2.6 ms), 248 triangles | – |
| far_cylinder | 0.05 | 30 ms (read 8.4 ms, mesh 4.1 ms), 176 triangles | 11 ms (read 1.9 ms, mesh 1.0 ms), 186 triangles | 58 ms (read 43 ms, mesh 3.6 ms), 932 triangles | 24 ms (read 4.7 ms, mesh 4.1 ms), 932 triangles | 11 ms (read 0.9 ms, mesh 0.5 ms), 124 triangles | 12 ms (read 1.0 ms, mesh 0.6 ms), 124 triangles | – |
| far_cylinder | 0.1 | 26 ms (read 7.5 ms, mesh 2.8 ms), 124 triangles | 13 ms (read 2.2 ms, mesh 1.0 ms), 186 triangles | 57 ms (read 43 ms, mesh 2.5 ms), 480 triangles | 17 ms (read 4.1 ms, mesh 2.6 ms), 480 triangles | 10 ms (read 0.8 ms, mesh 0.5 ms), 88 triangles | 11 ms (read 0.9 ms, mesh 0.6 ms), 88 triangles | – |
| far_cylinder | 0.5 | 23 ms (read 7.2 ms, mesh 2.4 ms), 100 triangles | 13 ms (read 1.8 ms, mesh 0.7 ms), 90 triangles | 58 ms (read 44 ms, mesh 1.5 ms), 160 triangles | 24 ms (read 6.8 ms, mesh 2.9 ms), 160 triangles | 14 ms (read 1.4 ms, mesh 0.5 ms), 36 triangles | 15 ms (read 1.5 ms, mesh 0.5 ms), 36 triangles | – |
| grooved_shaft | 0.0125 | 2.83 s (read 429 ms, mesh 2.32 s), 132,852 triangles | 388 ms (read 155 ms, mesh 208 ms), 96,252 triangles | 3.07 s (read 2.15 s, mesh 841 ms), 136,564 triangles | 1.71 s (read 811 ms, mesh 928 ms), 136,564 triangles | 348 ms (read 112 ms, mesh 221 ms), 94,248 triangles | 337 ms (read 117 ms, mesh 199 ms), 94,248 triangles | 178 ms (read 9.7 ms, mesh 153 ms), 94,748 triangles |
| grooved_shaft | 0.05 | 1.48 s (read 437 ms, mesh 1.03 s), 67,176 triangles | 242 ms (read 134 ms, mesh 97 ms), 48,124 triangles | 2.54 s (read 1.99 s, mesh 524 ms), 68,260 triangles | 1.10 s (read 543 ms, mesh 547 ms), 68,260 triangles | 200 ms (read 105 ms, mesh 83 ms), 47,624 triangles | 200 ms (read 111 ms, mesh 76 ms), 47,624 triangles | 89 ms (read 8.6 ms, mesh 68 ms), 48,124 triangles |
| grooved_shaft | 0.1 | 1.10 s (read 395 ms, mesh 689 ms), 47,624 triangles | 238 ms (read 132 ms, mesh 96 ms), 48,124 triangles | 2.41 s (read 1.95 s, mesh 456 ms), 48,160 triangles | 1.04 s (read 541 ms, mesh 489 ms), 48,160 triangles | 173 ms (read 106 ms, mesh 55 ms), 34,088 triangles | 172 ms (read 110 ms, mesh 50 ms), 34,088 triangles | 72 ms (read 8.5 ms, mesh 54 ms), 34,588 triangles |
| grooved_shaft | 0.5 | 1.02 s (read 401 ms, mesh 599 ms), 39,100 triangles | 240 ms (read 132 ms, mesh 96 ms), 48,060 triangles | 2.24 s (read 1.92 s, mesh 304 ms), 24,064 triangles | 862 ms (read 527 ms, mesh 315 ms), 24,064 triangles | 133 ms (read 103 ms, mesh 21 ms), 15,036 triangles | 140 ms (read 107 ms, mesh 19 ms), 15,036 triangles | 59 ms (read 8.4 ms, mesh 41 ms), 27,068 triangles |
| plate_100_holes | 0.0125 | 778 ms (read 157 ms, mesh 602 ms), 20,252 triangles | 115 ms (read 32 ms, mesh 69 ms), 26,292 triangles | 766 ms (read 574 ms, mesh 179 ms), 57,500 triangles | 287 ms (read 88 ms, mesh 188 ms), 57,500 triangles | 227 ms (read 23 ms, mesh 192 ms), 14,572 triangles | 227 ms (read 24 ms, mesh 191 ms), 14,572 triangles | 101 ms (read 2.0 ms, mesh 88 ms), 14,596 triangles |
| plate_100_holes | 0.05 | 444 ms (read 155 ms, mesh 272 ms), 10,940 triangles | 69 ms (read 29 ms, mesh 29 ms), 13,348 triangles | 687 ms (read 575 ms, mesh 100 ms), 27,608 triangles | 210 ms (read 87 ms, mesh 109 ms), 27,608 triangles | 90 ms (read 23 ms, mesh 57 ms), 7,692 triangles | 91 ms (read 24 ms, mesh 56 ms), 7,692 triangles | 54 ms (read 2.1 ms, mesh 40 ms), 7,820 triangles |
| plate_100_holes | 0.1 | 442 ms (read 157 ms, mesh 271 ms), 10,924 triangles | 55 ms (read 32 ms, mesh 15 ms), 6,876 triangles | 652 ms (read 580 ms, mesh 59 ms), 11,544 triangles | 166 ms (read 87 ms, mesh 63 ms), 11,544 triangles | 67 ms (read 23 ms, mesh 34 ms), 5,676 triangles | 68 ms (read 24 ms, mesh 33 ms), 5,676 triangles | 51 ms (read 2.0 ms, mesh 39 ms), 7,820 triangles |
| plate_100_holes | 0.5 | 448 ms (read 157 ms, mesh 275 ms), 10,924 triangles | 52 ms (read 29 ms, mesh 14 ms), 6,876 triangles | 630 ms (read 576 ms, mesh 41 ms), 5,268 triangles | 141 ms (read 87 ms, mesh 42 ms), 5,268 triangles | 41 ms (read 23 ms, mesh 7.9 ms), 2,844 triangles | 43 ms (read 24 ms, mesh 7.8 ms), 2,844 triangles | 51 ms (read 2.1 ms, mesh 40 ms), 7,820 triangles |
| plate_900_holes | 0.0125 | 23.1 s (read 3.87 s, mesh 19.2 s), 180,252 triangles | 968 ms (read 278 ms, mesh 662 ms), 234,292 triangles | 6.47 s (read 5.09 s, mesh 1.35 s), 404,184 triangles | 2.22 s (read 766 ms, mesh 1.42 s), 404,184 triangles | 11.1 s (read 190 ms, mesh 10.9 s), 129,772 triangles | 11.5 s (read 201 ms, mesh 11.2 s), 129,772 triangles | 4.36 s (read 16 ms, mesh 4.33 s), 129,796 triangles |
| plate_900_holes | 0.05 | 11.1 s (read 3.82 s, mesh 7.21 s), 97,340 triangles | 546 ms (read 242 ms, mesh 299 ms), 118,948 triangles | 5.85 s (read 5.08 s, mesh 747 ms), 194,208 triangles | 1.59 s (read 769 ms, mesh 795 ms), 194,208 triangles | 2.65 s (read 190 ms, mesh 2.44 s), 68,492 triangles | 2.81 s (read 201 ms, mesh 2.59 s), 68,492 triangles | 1.99 s (read 17 ms, mesh 1.96 s), 68,620 triangles |
| plate_900_holes | 0.1 | 11.2 s (read 3.85 s, mesh 7.33 s), 97,324 triangles | 388 ms (read 238 ms, mesh 127 ms), 61,276 triangles | 5.53 s (read 5.08 s, mesh 430 ms), 75,156 triangles | 1.24 s (read 773 ms, mesh 450 ms), 75,156 triangles | 1.55 s (read 190 ms, mesh 1.35 s), 50,476 triangles | 1.61 s (read 201 ms, mesh 1.39 s), 50,476 triangles | 1.90 s (read 16 ms, mesh 1.87 s), 68,620 triangles |
| plate_900_holes | 0.5 | 11.2 s (read 3.87 s, mesh 7.29 s), 97,324 triangles | 401 ms (read 257 ms, mesh 132 ms), 61,276 triangles | 5.39 s (read 5.08 s, mesh 287 ms), 32,444 triangles | 1.08 s (read 759 ms, mesh 304 ms), 32,444 triangles | 485 ms (read 191 ms, mesh 277 ms), 25,244 triangles | 511 ms (read 201 ms, mesh 297 ms), 25,244 triangles | 1.99 s (read 16 ms, mesh 1.96 s), 68,620 triangles |
| sheet_disc | 0.0125 | 246 ms (read 6.1 ms, mesh 226 ms), 4,768 triangles | 48 ms (read 12 ms, mesh 26 ms), 6,138 triangles | 50 ms (read 13 ms, mesh 25 ms), 6,768 triangles | 39 ms (read 3.6 ms, mesh 26 ms), 6,768 triangles | 29 ms (read 0.8 ms, mesh 20 ms), 3,368 triangles | 31 ms (read 0.8 ms, mesh 21 ms), 3,368 triangles | – |
| sheet_disc | 0.05 | 93 ms (read 5.7 ms, mesh 74 ms), 2,384 triangles | 28 ms (read 10 ms, mesh 9.7 ms), 3,066 triangles | 38 ms (read 13 ms, mesh 14 ms), 3,420 triangles | 29 ms (read 3.8 ms, mesh 15 ms), 3,420 triangles | 17 ms (read 0.8 ms, mesh 7.8 ms), 1,684 triangles | 18 ms (read 0.9 ms, mesh 8.0 ms), 1,684 triangles | – |
| sheet_disc | 0.1 | 67 ms (read 5.8 ms, mesh 47 ms), 1,684 triangles | 28 ms (read 9.8 ms, mesh 10 ms), 3,066 triangles | 37 ms (read 13 ms, mesh 14 ms), 3,420 triangles | 30 ms (read 3.7 ms, mesh 14 ms), 3,420 triangles | 13 ms (read 0.8 ms, mesh 4.1 ms), 1,192 triangles | 15 ms (read 0.9 ms, mesh 4.1 ms), 1,192 triangles | – |
| sheet_disc | 0.5 | 34 ms (read 5.7 ms, mesh 15 ms), 752 triangles | 21 ms (read 9.8 ms, mesh 4.1 ms), 1,530 triangles | 30 ms (read 13 ms, mesh 7.7 ms), 1,408 triangles | 24 ms (read 3.6 ms, mesh 7.9 ms), 1,408 triangles | 11 ms (read 0.8 ms, mesh 1.9 ms), 532 triangles | 10.0 ms (read 0.8 ms, mesh 1.6 ms), 532 triangles | – |
| tiny_pin | 0.0125 | 20 ms (read 5.7 ms, mesh 2.7 ms), 100 triangles | 11 ms (read 1.5 ms, mesh 0.6 ms), 90 triangles | 22 ms (read 11 ms, mesh 1.3 ms), 256 triangles | 13 ms (read 3.7 ms, mesh 1.5 ms), 256 triangles | 9.1 ms (read 0.8 ms, mesh 0.5 ms), 36 triangles | 13 ms (read 0.9 ms, mesh 0.6 ms), 36 triangles | – |
| tiny_pin | 0.05 | 20 ms (read 5.7 ms, mesh 2.7 ms), 100 triangles | 11 ms (read 1.4 ms, mesh 1.0 ms), 90 triangles | 23 ms (read 13 ms, mesh 0.9 ms), 92 triangles | 14 ms (read 3.7 ms, mesh 1.0 ms), 92 triangles | 9.0 ms (read 0.8 ms, mesh 0.3 ms), 16 triangles | 8.9 ms (read 0.8 ms, mesh 0.3 ms), 16 triangles | – |
| tiny_pin | 0.1 | 19 ms (read 5.7 ms, mesh 2.7 ms), 100 triangles | 10 ms (read 1.4 ms, mesh 0.6 ms), 90 triangles | 19 ms (read 10 ms, mesh 0.7 ms), 44 triangles | 14 ms (read 3.7 ms, mesh 0.9 ms), 44 triangles | 7.1 ms (read 0.8 ms, mesh 0.3 ms), 12 triangles | 7.3 ms (read 0.8 ms, mesh 0.3 ms), 12 triangles | – |
| tiny_pin | 0.5 | 20 ms (read 5.7 ms, mesh 2.7 ms), 100 triangles | 9.9 ms (read 1.4 ms, mesh 0.6 ms), 90 triangles | 22 ms (read 11 ms, mesh 0.7 ms), 36 triangles | 13 ms (read 3.6 ms, mesh 0.9 ms), 36 triangles | 9.0 ms (read 0.8 ms, mesh 0.3 ms), 8 triangles | 7.6 ms (read 0.8 ms, mesh 0.3 ms), 8 triangles | – |
| torus_ring | 0.0125 | 206 ms (read 6.2 ms, mesh 186 ms), 12,218 triangles | 36 ms (read 1.8 ms, mesh 22 ms), 16,640 triangles | 52 ms (read 20 ms, mesh 23 ms), 9,968 triangles | 37 ms (read 3.8 ms, mesh 24 ms), 9,968 triangles | 15 ms (read 0.7 ms, mesh 8.4 ms), 4,772 triangles | 19 ms (read 0.8 ms, mesh 7.8 ms), 4,772 triangles | 24 ms (read 0.1 ms, mesh 14 ms), 15,978 triangles |
| torus_ring | 0.05 | 56 ms (read 6.3 ms, mesh 34 ms), 3,102 triangles | 19 ms (read 1.7 ms, mesh 5.9 ms), 4,224 triangles | 37 ms (read 19 ms, mesh 7.9 ms), 2,570 triangles | 21 ms (read 4.0 ms, mesh 8.0 ms), 2,570 triangles | 10 ms (read 0.8 ms, mesh 2.1 ms), 1,286 triangles | 12 ms (read 0.9 ms, mesh 2.4 ms), 1,286 triangles | 11 ms (read 0.1 ms, mesh 4.0 ms), 4,084 triangles |
| torus_ring | 0.1 | 39 ms (read 6.1 ms, mesh 20 ms), 1,894 triangles | 14 ms (read 1.8 ms, mesh 2.5 ms), 1,600 triangles | 37 ms (read 19 ms, mesh 5.6 ms), 1,760 triangles | 20 ms (read 4.1 ms, mesh 5.9 ms), 1,760 triangles | 13 ms (read 0.8 ms, mesh 1.2 ms), 632 triangles | 11 ms (read 0.8 ms, mesh 3.5 ms), 632 triangles | 10 ms (read 0.1 ms, mesh 2.4 ms), 2,108 triangles |
| torus_ring | 0.5 | 27 ms (read 6.1 ms, mesh 8.5 ms), 780 triangles | 11 ms (read 1.7 ms, mesh 1.2 ms), 544 triangles | 33 ms (read 19 ms, mesh 2.1 ms), 304 triangles | 15 ms (read 3.9 ms, mesh 2.4 ms), 304 triangles | 8.0 ms (read 0.8 ms, mesh 0.5 ms), 154 triangles | 11 ms (read 0.8 ms, mesh 0.5 ms), 154 triangles | 8.4 ms (read 0.1 ms, mesh 1.1 ms), 432 triangles |
| torus_ring_nurbs | 0.0125 | 431 ms (read 12 ms, mesh 405 ms), 14,690 triangles | 48 ms (read 4.9 ms, mesh 33 ms), 16,640 triangles | 57 ms (read 26 ms, mesh 23 ms), 9,972 triangles | 43 ms (read 7.9 ms, mesh 23 ms), 9,968 triangles | 94 ms (read 1.4 ms, mesh 79 ms), 32,832 triangles | 44 ms (read 1.6 ms, mesh 34 ms), 16,384 triangles | – |
| torus_ring_nurbs | 0.05 | 97 ms (read 12 ms, mesh 71 ms), 3,692 triangles | 22 ms (read 5.4 ms, mesh 9.0 ms), 4,224 triangles | 44 ms (read 26 ms, mesh 7.7 ms), 2,568 triangles | 28 ms (read 7.8 ms, mesh 7.9 ms), 2,566 triangles | 31 ms (read 1.3 ms, mesh 17 ms), 8,224 triangles | 17 ms (read 1.6 ms, mesh 7.4 ms), 4,096 triangles | – |
| torus_ring_nurbs | 0.1 | 78 ms (read 12 ms, mesh 51 ms), 2,344 triangles | 18 ms (read 4.8 ms, mesh 5.2 ms), 2,288 triangles | 42 ms (read 26 ms, mesh 5.6 ms), 1,762 triangles | 22 ms (read 8.0 ms, mesh 5.9 ms), 1,760 triangles | 23 ms (read 1.3 ms, mesh 14 ms), 6,514 triangles | 17 ms (read 1.6 ms, mesh 7.9 ms), 3,770 triangles | – |
| torus_ring_nurbs | 0.5 | 32 ms (read 12 ms, mesh 8.7 ms), 500 triangles | 14 ms (read 4.8 ms, mesh 1.8 ms), 608 triangles | 39 ms (read 26 ms, mesh 2.0 ms), 304 triangles | 20 ms (read 7.8 ms, mesh 2.3 ms), 304 triangles | 12 ms (read 1.3 ms, mesh 3.1 ms), 960 triangles | 11 ms (read 1.6 ms, mesh 1.7 ms), 576 triangles | 10 ms (read 0.2 ms, mesh 4.0 ms), 1,082 triangles |
| washer | 0.0125 | 38 ms (read 7.3 ms, mesh 15 ms), 756 triangles | 16 ms (read 3.6 ms, mesh 2.5 ms), 1,148 triangles | 34 ms (read 17 ms, mesh 5.8 ms), 1,600 triangles | 21 ms (read 4.4 ms, mesh 6.3 ms), 1,600 triangles | 10.0 ms (read 1.0 ms, mesh 2.1 ms), 536 triangles | 8.7 ms (read 1.1 ms, mesh 1.9 ms), 536 triangles | – |
| washer | 0.05 | 26 ms (read 7.2 ms, mesh 7.0 ms), 380 triangles | 10 ms (read 2.2 ms, mesh 1.6 ms), 572 triangles | 31 ms (read 17 ms, mesh 3.1 ms), 624 triangles | 17 ms (read 4.5 ms, mesh 3.4 ms), 624 triangles | 11 ms (read 0.9 ms, mesh 0.9 ms), 272 triangles | 10 ms (read 1.0 ms, mesh 1.1 ms), 272 triangles | – |
| washer | 0.1 | 23 ms (read 7.2 ms, mesh 5.2 ms), 284 triangles | 12 ms (read 2.2 ms, mesh 0.9 ms), 284 triangles | 28 ms (read 17 ms, mesh 2.4 ms), 424 triangles | 16 ms (read 4.5 ms, mesh 2.7 ms), 424 triangles | 12 ms (read 1.0 ms, mesh 0.8 ms), 192 triangles | 11 ms (read 1.0 ms, mesh 0.8 ms), 192 triangles | – |
| washer | 0.5 | 22 ms (read 7.2 ms, mesh 4.0 ms), 208 triangles | 9.1 ms (read 2.1 ms, mesh 0.8 ms), 188 triangles | 26 ms (read 17 ms, mesh 1.4 ms), 128 triangles | 15 ms (read 4.6 ms, mesh 1.6 ms), 128 triangles | 8.8 ms (read 1.0 ms, mesh 0.4 ms), 88 triangles | 12 ms (read 1.0 ms, mesh 0.6 ms), 88 triangles | 9.3 ms (read 0.2 ms, mesh 1.8 ms), 144 triangles |
