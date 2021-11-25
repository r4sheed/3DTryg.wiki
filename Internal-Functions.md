[Home](Home) ▸ [Internal Functions][Internal Functions] ▸ **Internal Functions**

#### <a name="Tryg3D::RandomFloat">Tryg3D::RandomFloat`(const Float:min, const Float:max, accuracy = TRYG3D_DEFAULT_RANDOM_ACCURACY)`</a>
>* **Parameters:**
>    * const Float:min.
>    * const Float:max.
>    * accuracy = TRYG3D_DEFAULT_RANDOM_ACCURACY.
>* **Returns:**
>    * Float value.

The minimum value must be greater than or equal to 0

***

#### <a name="Tryg3D::DeCompressRotation">Tryg3D::DeCompressRotation`(Float:rotation)`</a>
>* **Parameters:**
>    * Float:rotation.
>* **Returns:**
>    * Float rotation value.

Returns a rotation of -180.0 degrees to 180.0 degrees

***

#### <a name="Tryg3D::SwapInt">Tryg3D::SwapInt`(&variable1, &variable2)`</a>
>* **Parameters:**
>    * &variable1.
>    * &variable2.
>* **Returns:**
>    * Return none.

Swaps **_int_** values with each other

***

#### <a name="Tryg3D::SwapFloat">Tryg3D::SwapFloat`(&Float:variable1, &Float:variable2)`</a>
>* **Parameters:**
>    * &Float:variable1.
>    * &Float:variable2.
>* **Returns:**
>    * Return none.

Swaps **_float_** values with each other

***

#### <a name="Tryg3D::RecoilVector">Tryg3D::RecoilVector`(&Float:vx, &Float:vy, &Float:vz, const Float:sx, const Float:sy, const Float:sz)`</a>
>* **Parameters:**
>    * &Float:vx.
>    * &Float:vy.
>    * &Float:vz.
>    * const Float:sx.
>    * const Float:sy.
>    * const Float:sz.
>* **Returns:**
>    * Return none.

***

#### <a name="Tryg3D::NormalizeVector">Tryg3D::NormalizeVector`(&Float:x, &Float:y, &Float:z = 0.0)`</a>
>* **Parameters:**
>    * &Float:x.
>    * &Float:y.
>    * &Float:z = 0.0.
>* **Returns:**
>    * Vector length.

Converts a vector value to a range from 0 to 1

***