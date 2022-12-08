To rotate a datamatrix use

`LaserObject.rotate(angle)`

the filling has to be rotated the opposite way (don't know why)

`fillangle = angle *= -1;`
`LaserObject.fillAngle(fillangle)`

