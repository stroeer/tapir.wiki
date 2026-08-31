> [!WARNING]
> **This package no longer exists.** `stroeer.coremedia` is not in the repository any more.
> For the current packages read [the buf schema registry](https://buf.build/stroeer/tapir/docs/main:stroeer.core.v1). Kept for historical context only.

# Protocol Documentation
<a name="top"></a>

## Table of Contents

- [stroeer/coremedia/v1/curated_stage.proto](#stroeer/coremedia/v1/curated_stage.proto)
    - [CuratedArticle](#stroeer.coremedia.v1.CuratedArticle)
    - [CuratedStage](#stroeer.coremedia.v1.CuratedStage)
  
- [stroeer/coremedia/v1/curation_service.proto](#stroeer/coremedia/v1/curation_service.proto)
    - [GetCuratedStagesRequest](#stroeer.coremedia.v1.GetCuratedStagesRequest)
    - [GetCuratedStagesResponse](#stroeer.coremedia.v1.GetCuratedStagesResponse)
  
    - [CurationService](#stroeer.coremedia.v1.CurationService)
  
- [Scalar Value Types](#scalar-value-types)



<a name="stroeer/coremedia/v1/curated_stage.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## stroeer/coremedia/v1/curated_stage.proto



<a name="stroeer.coremedia.v1.CuratedArticle"></a>

### CuratedArticle



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [int64](#int64) |  |  |
| curated_headline | [string](#string) |  |  |






<a name="stroeer.coremedia.v1.CuratedStage"></a>

### CuratedStage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| articles | [CuratedArticle](#stroeer.coremedia.v1.CuratedArticle) | repeated |  |
| stage_label | [string](#string) |  |  |
| stage_id | [string](#string) |  |  |
| list_id | [int64](#int64) |  |  |





 

 

 

 



<a name="stroeer/coremedia/v1/curation_service.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## stroeer/coremedia/v1/curation_service.proto



<a name="stroeer.coremedia.v1.GetCuratedStagesRequest"></a>

### GetCuratedStagesRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| stage_ids | [string](#string) | repeated |  |






<a name="stroeer.coremedia.v1.GetCuratedStagesResponse"></a>

### GetCuratedStagesResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| stages | [CuratedStage](#stroeer.coremedia.v1.CuratedStage) | repeated |  |





 

 

 


<a name="stroeer.coremedia.v1.CurationService"></a>

### CurationService


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetCuratedStages | [GetCuratedStagesRequest](#stroeer.coremedia.v1.GetCuratedStagesRequest) | [GetCuratedStagesResponse](#stroeer.coremedia.v1.GetCuratedStagesResponse) |  |

 



## Scalar Value Types

| .proto Type | Notes | C++ | Java | Python | Go | C# | PHP | Ruby |
| ----------- | ----- | --- | ---- | ------ | -- | -- | --- | ---- |
| <a name="double" /> double |  | double | double | float | float64 | double | float | Float |
| <a name="float" /> float |  | float | float | float | float32 | float | float | Float |
| <a name="int32" /> int32 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint32 instead. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="int64" /> int64 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint64 instead. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="uint32" /> uint32 | Uses variable-length encoding. | uint32 | int | int/long | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="uint64" /> uint64 | Uses variable-length encoding. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum or Fixnum (as required) |
| <a name="sint32" /> sint32 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int32s. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sint64" /> sint64 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int64s. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="fixed32" /> fixed32 | Always four bytes. More efficient than uint32 if values are often greater than 2^28. | uint32 | int | int | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="fixed64" /> fixed64 | Always eight bytes. More efficient than uint64 if values are often greater than 2^56. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum |
| <a name="sfixed32" /> sfixed32 | Always four bytes. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sfixed64" /> sfixed64 | Always eight bytes. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="bool" /> bool |  | bool | boolean | boolean | bool | bool | boolean | TrueClass/FalseClass |
| <a name="string" /> string | A string must always contain UTF-8 encoded or 7-bit ASCII text. | string | String | str/unicode | string | string | string | String (UTF-8) |
| <a name="bytes" /> bytes | May contain any arbitrary sequence of bytes. | string | ByteString | str | []byte | ByteString | string | String (ASCII-8BIT) |

