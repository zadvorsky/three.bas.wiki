THREE.BAS provides a number of reusable GLSL functions available on the `THREE.BAS.ShaderChunk` object. You can include them in a material by referencing them in the `vertexFunctions` parameter, i.e.:  

    var material = new THREE.BAS.BasicAnimationMaterial({  
      vertexFunctions: [  
        THREE.BAS.ShaderChunk['ease_cubic_in']  
      ]  
    });  

Each chunk contains one or more functions which you can use though out the shader.

## Penner Easing Functions
All the standard Penner easing functions are implemented. Each function is defined in its own chunk, and should be included separately. The naming/usage convention is as follows:

**Chunk name**  

`THREE.BAS.ShaderChunk['ease_quad_in']`
   
**Functions**  

`float easeQuadIn(float p);`  

**p** float between `0.0` and `1.0`    
**returns** eased float between `0.0` and `1.0`
  
`float easeQuadIn(float t, float b, float c, float d);`  

**t** current time  
**b** initial value  
**c** delta value  
**d** duration   
**returns** eased float in the form of `b + ease(t / d) * c`  

There are two exceptions: `ease_back` and `ease_elastic`. These have additional signatures with extra parameters.

`float easeBackIn(float p, float amplitude);`  
`float easeBackIn(float t, float b, float c, float d, float amplitude);`  

**amplitude** defaults to `1.70158`

`float easeElasticIn(float p, float amplitude, float period);`  
`float easeElasticIn(float t, float b, float c, float d, float amplitude, float period);`  

**amplitude** defaults to `1.0`  
**period** defaults to `0.3`  

See **TODO LINK** for all the easing functions and their names

## Bezier Curve Easing
In addition, you can use bezier curve based easing. This works the same way as easing in css, see http://cubic-bezier.com/.

**Chunk name**  

`THREE.BAS.ShaderChunk['ease_bezier']`  

**Functions**   

`float easeBezier(float p, vec4 curve);`  
`float easeBezier(float t, float b, float c, float d, vec4 curve);`  

**curve** vec4 definition of the curve in the form of (x1, y1, x2, y2)  

See **TODO LINK** for usage example.

## Quaternion Rotation
Quaternions are used for rotation calculations instead of matrices because they take less space (4 floats instead of 16). They also require less trig functions to compute.

**Chunk name**  

`THREE.BAS.ShaderChunk['quaternion_rotation']`  

**Functions**  

`vec3 rotateVector(vec4 q, vec3 v);`  
**q** quaternion  
**v** vector to be transformed  
**returns** transformed vector `v`. The original vector is currently not modified  

`vec4 quatFromAxisAngle(vec3 axis, float angle);`  
**axis** normalized axis  
**angle** angle in radians  
**returns** quaternion which can be used in `rotateVector`  

See **TODO LINK** for usage example.

## Cubic Bezier Curve
Calculates the position on a Bezier curve based on a value between `0.0` and `1.0`.

**Chunk name**  

`THREE.BAS.ShaderChunk['cubic_bezier']`  

**Functions**  

`vec3 cubicBezier(vec3 p0, vec3 c0, vec3 c1, vec3 p1, float t);`  
**p0** first anchor point  
**c0** first control point  
**c1** second control point  
**p1** second anchor point  
**t** float between `0.0` and `1.0`  
**returns** position on bezier curve  

A `vec2` version is also included. See **TODO LINK** for usage example.

## Catmull-Rom Spline
Calculates the position on a Catmull-Rom spline based on a value between `0.0` and `1.0`. The spline definition should have at least 4 points. Closed splines are currently not supported.

**Chunk name**  

`THREE.BAS.ShaderChunk['catmull_rom']`  

**Functions**  

`vec3 catmullRom(vec3 p0, vec3 p1, vec3 p2, vec3 p3, float t);`  
**p0** first anchor point  
**p1** second anchor point  
**p2** third anchor point  
**p3** fourth anchor point  
**t** float between `0.0` and `1.0`  
**returns** position on spline  

`vec3 catmullRom(vec3 p0, vec3 p1, vec3 p2, vec3 p3, vec2 c, float t);`  
**p0** first anchor point  
**p1** second anchor point  
**p2** third anchor point  
**p3** fourth anchor point  
**c** vec2 describing the curviness of the spline, defaults to (0.5, 0.5)
**t** float between `0.0` and `1.0`  
**returns** position on spline  

`vec2` and `float` versions are also included. See **TODO LINK** for usage example.