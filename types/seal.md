# PASERK Type: seal

This PASERK is a secret key intended for `local` PASETOs, encrypted with an
asymmetric wrapping key.

## Format

    k[version].seal.[data]

### ID Serialization

See [lid](lid.md).

## Operations

See [PKE](../operations/PKE.md) for the algorithms used to perform
asymmetric encryption.

When serializing, `[data]` will be the base64url-encoded payload consisting
of the return values of the appropriate Encryption operation from the
[PKE](../operations/PKE.md) document, for this PASERK version.
These values will be concatenated together in the order the PKE document specifies
prior to base64url encoding.

### Versions 5 and 6

`[data]` is the unpadded base64url encoding of `t || xc || edk`. Reject invalid
base64url and payloads whose decoded length differs from the version's total
below before parsing the fields or decapsulating `xc`.

| Version | Authentication tag (`t`) | KEM ciphertext (`xc`) | Encrypted data key (`edk`) | Total |
|---------|--------------------------|-----------------------|----------------------------|-------|
| 5       | 48 bytes                 | 1568 bytes            | 32 bytes                   | 1648 bytes |
| 6       | 32 bytes                 | 1120 bytes            | 32 bytes                   | 1184 bytes |

## Examples

```
k1.seal.QmXSEH_ei6jX3xvcZ5_l4k53mBTgJSRHWS07MB56tX0hBUqKE-ur-SdjRn68DF_j9BbUSif5kqAn4h7ozfW1IRr4tp26_gVdSN9wUcCMVFpc7kF_unOd8dJlqKuxAxy8pfVRtN5no12JKogWU9EBE1y8iv6k1CDetlU8htQsBhvpcNigBhFooNt8J2UZrNppDSlzO-bqJcz7gPFpqdp31wwCi9PIoaUG52GHTRrm600p6FftQ9V2XdnA5gL0TZQhRG3EstYR9s6p-Irrs7BcqH5QpC0ZRLcnsJHMkSvX79g7fkiJeEHbLRTjE0xUT8sUk6fxgSNJws8XDsBU-4p74OKW3GyZmtbxwhHN6hO4OJHRtV3MoLRJMDUVYCVfDVkEMYXd9kOq9_rRgeP_cCnHhbLncIpEUUfvLB_8OAesU6h88ulKDdsyIs2a7HCrvjfKwni4iz8yAabUf7JTzieoX9zRsYe52i6vmujSgiuiwKS_EbdPTKNiPu308QHfu_bubXYkRXmU6ieziqU1f4FAklxGNK9sZpK_uEYIUrhiT6uqIJmkMU410XFnVwkebd6OGXFoGvvIyaq0iPaF---fHXyCnmI9fyjV0kHy57I18pbDY-ujMUCnjZ-yYYmk2DyhYPURq50yNVptIjx7B8mU660KPWkACO1NUQhIdACDkHseNb7mER71l64A0Hmu9PZB4VHBH4NBhtdvll2vIVcLPk-BdDa1PziJy6QZweIel-IufvLl1awLu67d2D8DJw25NAPuCsdrfZMMqhe02nAmGg
``` 

```
k2.seal.rJZgCJrVrUFRPehByeSoO1wAUxG072_yZcyHKARrNU_ShbDBbW6xKtQl7se_PZZ9z1z484vcWmp0iTWGcVplCj2oZClme5JBCQeYSqc2lDev3xTFgOiRxX71gnnxSBkO
```

```
k3.seal.utQTzb7zGDXC-apbXsIby7yFZxoFFzUb40J1-zszMIjNkf3WLwEmqj9fuQwA8IKfAyWOvtZAxT4--kzAkYEKk492x2bypDps_a1Gsp-L9we22lWEkNVpqA-DWr9uoTRhSWRh87hFNla5ZzrpqMgeP1UOSDGKuRs62gZxFhCzsLka
```

```
k4.seal.3-VOL4pX5b7eV3uMhYHfOhJNN77YyYtd7wYXrH9rRucKNmq0aO-6AWIFU4xOXUCBk0mzBZeWAPAKrvejqixqeRXm-MQXt8yFGHmM1RzpdJw80nabbyDIsNCpBwltU-uj
```

```
k5.seal.fKEPAzauPd1I39CAgE2sKzoOX5pf4FkoQlMDvlscxvWUc07U3uvNDMLDzN25tcRdkhh4MIqW80pRxC_toaxOYOM_8pYzUnPd0FkoQ3rIic0SNXR2AvyOzKPLoGJVxA3loDlVdvgRRHpyefRQoJwVplvVyzXhJpLMyVyjY1R5nBb_D1ffLC9Nltwy8u5jzfN3NG_Wf-eH6gn8zt1wBM2537m64YtAzVQ03R2cPCFspLKrj_kpzjm-LuOBHT3eBJ28RJUjh5zSquV1SEy3BuCwVzftBU1_-wv_2n0oJRHT8iAF3djZn35CsOOiqYkk-iKhSJJEqkF3_TjAnC9AvVhUGVMCds1gIUJMt5cNDLExqegMCZ2eBhmuGB1mPqcpFh88vWA-6J0cCMaUTS1UfdKI1AIteG5TWWObeLMrdNrOJ6XQ-BW4sf2JvKeDUXfvDtcF2e8qYtOP4tXe8y1C7hAABfSxFqE5DB54VWABWCnItROO8LfLYYNXSOayJjXbg2SHKC5TLPZVcM89cFc_N60q2fwB11osgjr7dql4g5WOavJL6nFuWpKiHwVY8HcwUBDpL6owgyD2AjXyEindgbJ-vcV_HlHvpwe1mG1DGsiis4E2HGCSUtQ1sxeekz6vT1VgoTBzAt3mW7AJOPmlgl8rtamtt8eQ7A5gv2zwWV9C7swfL-Axap7NrCge9ojg9r3OhXlrUOXQyf_HvpYd2BY4xSWAEwLP343gyag3MgLd90Zpls32RlhY1dBLhSYt1XOlaSwgHZ5atwU26j8JfKD0JkwRU3ZfBRsriVXfjkRR7keiJK7kJMfJ8OL-Wj8tT7FJ3wDm3zPBxJAYxWb5SrBom3bD5IDgAYTn4RL67v2YKizRTT63q3fVuCbWoo1-oArTApYdwg1pCPkb94Pdmv3x_3yNnKCHpuInI1TVtb2DbXA-9_4mf3tD7PHBGooLC2XJ7rHmUKqGnwn94ZTszDtoMOFovzz8De9pHCYrPwoJnhgYzUiIRj5uZiM1qMc4xVyOFARvsN5zEBqqQSqkQw_EW-q2Wxu16Et8GUEuh-Pt2T7nOuko7w3QDJ8rq1FI9Xuwbr5qvOopzb0bOiEd6_RlsOWllu3XvJTbgTRlH9Cz4jvhl_3Rvo2MIsb1amrOk_MCKw4TkBPTk58v4Bhq09j9JyKw6TfFNL73hNXg7YlkQ0gM73ErVzAeN_c514q5KFy3cd_A610c6DiQkqECX7_gQ_UA4kVgCz1ACyM67g87X07RABz0xOngwdm8anaapJrGowCrkOjbp-xFJBurT7433d0qfB6-CRIOpAHzz2T34e73-Z9xDPTMnsyfc1Zbji4N0z-3_DUb7uqrruvOmWyFnzicxrSLA-KpxpAl0vdh1AXOZChtTmZj7If2znDwzIC-5a5pj7BK5b_S3dGrJOJUdxd8cGtTV3ZSeZBE9109JvegTNvt7mAA94HKpylxNj9dJy1okVK0ITFbv8DNY1JHslOiL0IzkB8UqgqTFhfnxpEpCO_k5l75y2h7kR6aQZEBUowixWoM5CowOOrIBM_78Xuqk2LTBiIF3qiinfLcKchy_78tqON4QhWy4N1Dht-SDl5ecvHiFUbJicz8i7jQyf4qyJLKVRI9HGWsqAAmdn9bE6VaFhuPXxh2p991DwMQF5yO6B4xWWQUa3Y4JuwK8SOpIzLfBYKt1RJeQ36v1tQbz6-7RYIv2QefIn0iMvaQyt4XrPG_wW-b8TCz6TFRoVPb17ehKnaGNubbkswvFXmtZe2i_dYwTZIP8jae57_geEHMSvjBFQFx0oPndfidp7_n1kEwDcbzMS5FiPw8TLJ6sBduX1lZdmnrejdvG5xzYWOhaL7l0vrNhqoGAJdJlCrRfSbFocDBOkSWh4z8_8OvC8LQZ-yEc9eTgreuszP-dgBXiWPNDXGvUq_AKcb4ILRNfZtc-Y2cIkN4vvmObC8Yjc1qvRgFM7Jhe2YRrvvALHn4q_YCKunLeWZoyuAwqr6WfSZW_wYvEzM_Tt-I0lp5lH8S-2423rlGksYmY2_fVKaGXpWV0RmeeiBSkYP8uHuAZDlYtGJOnpT4Ii2IvHsAIQEyXtFQP4cZG0qrnPEaF3UAFQduZR720TFXobf84wUEZUaDeH2eK2eso_P9GR1GCDK2hyQMc6VSItavNtmft_PrLJW-GwgbOhuhpVkMoQ
```

```
k6.seal.mSXQeAAa0NEf6wlue3R3Wa9owyK1qylScRMEclbx01yzpLNcGxLp-F_BxRxx1IuWotvaiMMmgh2JHOopmXPGftgUjhOTHCVsEcNoQyfB-EcE_hooCFnWqQBImpceICKJMAKH1HL32yFig12FD0MNNykP1HzF21AbFHTMtAqNpPY7Q-PXNLfjQH3vyEWHWsS9bargFvaW54WWqDDIEga9JvzR7LEKsZ29tEzKYU8JbEamVP1zEvH-ZDybhxosOIe7lO_rIsDq98siZb-GR2-tydCw1ldP-ZH8WvqD5mSyMM9cmT8H37ZzjtAzcY7ayHkvXpJ-9hsz80Rn4twVYB5poSZ2aY6klHkJLb7UnQjZMT7H0JCx8voFG8cDUCSwMlLxeAqY6XIA02JETrWb3sgjTBq07FZmsSqmgQcEifHz_nuzkFLkL5lrkLmL54nBGsZ2GNGU0VxWwbBZAJs7PPzYvSRg1wIgU-WZNX_alnFwuZiRtxqnDmRzSC1IVNsaY0dF5rIbsA6U1Cf7IHr0UYBjAHUsjXfaRnyr081TYUdIU8nZNR2mvcSU0h_0kBC1M-AXb274UB02KN-2EwrRaO5inFzd-xivWH92zWdLW4v5HXkj2Ps23g_k881nJ6VKoDHnKX_ZEw5k4c6Q0Uz5xdDUFvK2vg9DUprcrp0Lyg6QbDTSgN1LK6KvbnZRBZUfelebWrAvE9BNBk7PdHUzO0gpRY1q17x6v9VvaXqTGRKgsZlTLmBgxmze-fjPXbE4GOsufOCzg_vZZuCxMtIDkXQkc0CsGJdZyW9Zf2NRoy7vsyQWbSDHoZNSjYAmIr5sZ-d4YAkhW5Xj4oiBZpMFnCY-GRhFXRAZUyCmRII8CHcNPXRR9Qd7K7IEym4k7IyxPdMrAxWxYM80_tlPVjIsaq3EIJykH5-zUmD5QQEbBhnakrOQuf1q32HCFW8xYkrRiOtihxf2zAqiobW3imNNIk6aVPUptU6IDnFu5-10jmvQI5ogMgKYiUtVxT9q7jCMOstuD9bYqGn2lhRWNYeVaJy0E7Hi9AdzASjmDmBgFp0fefkqlppz5SSm9zPYgFnsqUHFEX7ELfxHP0aBltsy4RfBlQrHOP2OPIz38zY2HL16gyXU9vWpn5uDYTv50rC1ZDAf9iO-FQDNisZcgXrYHam6AF6dRT769XdcXGuOF4ICZbYSHyhKh3rBy8sQbCp9G1GZG6jpRPVBg_AZXAC79_4VRTHtD61L0Bg--60X2DBQ7hwV2ao6YhjWs7cBII9QZl089wdOTsVLUlT6y-KcmHTXPYM3w9R8UUILTIRU3FcT3PMyavNWS5B5RrxPXIEYePEU-_RD0XjOGe5jLLuMM5ocd4tXflj0MYp31UCKmBiapo18rfZtX_5uFDCZrOLbltd5XmahN0-VvMN_Kce8K-ULptuO53RuIX6y-HXSZm5SCi_gKJ4rJ3O1GIdY6u_Qt7HiEVcM0ffZiC0OzbLpB68cXyzd5rfqBhMxPVh3g85fOwV06Bbv8YSLZl7vavw0cv1NWVK5g8mCmbCIBZejq57_Lg_kdeWp04mgjUimHnu50hw
```
