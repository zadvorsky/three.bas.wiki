THREE.BAS provides a number of reusable GLSL functions available on the `THREE.BAS.ShaderChunk` object. You can include them in a material by referencing them in the `vertexFunctions` parameter, i.e.:  

    var material = new THREE.BAS.BasicAnimationMaterial({  
      vertexFunctions: [  
        THREE.BAS.ShaderChunk['ease_cubic_in']  
      ]  
    });  

## Penner Easing Functions
All the standard Penner easing functions are implemented. Each function is defined in its own chunk, and should be included separately. The naming/usage convention is as follows:

**Chunk name**  
`THREE.BAS.ShaderChunk['ease_quad_in']`
   
**Signature 1**  
`float easeQuadIn(float p);`  

**p** float between `0.0` and `1.0`    
**returns** eased float between `0.0` and `1.0`

**Signature 2**  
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

`float easeBezier(float p, vec4 curve)`  
`float easeBezier(float t, float b, float c, float d, vec4 curve)`  

**curve** vec4 definition of the curve in the form of (x1, y1, x2, y2)  

See **TODO LINK** for usage example