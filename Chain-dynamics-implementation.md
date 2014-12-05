Strent (**str**ain+**ent**anglement) and chain dynamics are calculated using CUDA GPU kernels.

![](https://dl.dropboxusercontent.com/u/7520862/5CReMN.png =250x)

We have 2 types of kernels:

### 1. _strent_kernel_

Here strent-related quantities are calculted. We're using 2D arrays and kernels to work with strents.

a. Apply strent creation or destruction calculated previous and shift other strent respectively

    float4 QN;
    if (fetch_new_strent(i, oft))
        QN = d_new_strent[j]; //if new strent should go here
    else
        QN = tex2D(t_a_QN, make_offset(i, oft), j);

    float tcd;
        if (dCD_flag) { //If constraint dynamics is enabled
            if (fetch_new_strent(i, oft))
                tcd = d_new_tau_CD[j];
	    else
        	tcd = tex2D(t_a_tCD, make_offset(i, oft), j);
	} else
		tcd = 0;

b. Calculate probabilities for one Kuhn step to jump _to_ or _from_ next strent

    float2 wsh = make_float2(0.0f, 0.0f); //Variable for shifting probability

    float sig1 = __fdividef(0.75f, QN.w * (QN.w + 1));
    float sig2 = __fdividef(0.75f, QN2.w * (QN2.w - 1));
    float prefact1 = (Q == 0.0f) ? 1.0f : __fdividef(QN.w, (QN.w + 1));
    float prefact2 = (Q2 == 0.0f) ? 1.0f : __fdividef(QN2.w, (QN2.w - 1));
    float f1 = (Q == 0.0f) ? 2.0f * QN.w + 0.5f : QN.w;
    float f2 = (Q2 == 0.0f) ? 2.0f * QN2.w - 0.5f : QN2.w;
    float friction = __fdividef(2.0f, f1 + f2);
    wsh.x = friction * __powf(prefact1 * prefact2, 0.75f)* __expf(Q * sig1 - Q2 * sig2); //P

c. Write 

### 2. _chain_kernel_