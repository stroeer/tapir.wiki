> [!WARNING]
> Stale generated snapshot. The package still exists, but read
> [the buf schema registry](https://buf.build/stroeer/tapir/docs/main:stroeer.core.v1) for the current definitions — it is regenerated on every tag.

# Protocol Documentation
<a name="top"></a>

## Table of Contents

- [stroeer/core/v1/article.proto](#stroeer/core/v1/article.proto)
    - [Article](#stroeer.core.v1.Article)
    - [Article.FieldsEntry](#stroeer.core.v1.Article.FieldsEntry)
    - [Asset](#stroeer.core.v1.Asset)
    - [Asset.FieldsEntry](#stroeer.core.v1.Asset.FieldsEntry)
    - [Author](#stroeer.core.v1.Author)
    - [Body](#stroeer.core.v1.Body)
    - [BodyNode](#stroeer.core.v1.BodyNode)
    - [BodyNode.FieldsEntry](#stroeer.core.v1.BodyNode.FieldsEntry)
    - [Element](#stroeer.core.v1.Element)
    - [Metadata](#stroeer.core.v1.Metadata)
    - [References](#stroeer.core.v1.References)
    - [Section](#stroeer.core.v1.Section)
  
    - [AssetType](#stroeer.core.v1.AssetType)
    - [ContentSubType](#stroeer.core.v1.ContentSubType)
    - [ContentType](#stroeer.core.v1.ContentType)
    - [ElementRelation](#stroeer.core.v1.ElementRelation)
    - [ElementType](#stroeer.core.v1.ElementType)
  
- [stroeer/core/v1/core_article_service.proto](#stroeer/core/v1/core_article_service.proto)
    - [GetArticleRequest](#stroeer.core.v1.GetArticleRequest)
  
    - [ArticleService](#stroeer.core.v1.ArticleService)
  
- [Scalar Value Types](#scalar-value-types)



<a name="stroeer/core/v1/article.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## stroeer/core/v1/article.proto



<a name="stroeer.core.v1.Article"></a>

### Article



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [int64](#int64) |  |  |
| type | [ContentType](#stroeer.core.v1.ContentType) |  |  |
| sub_type | [ContentSubType](#stroeer.core.v1.ContentSubType) |  |  |
| references | [References](#stroeer.core.v1.References) |  |  |
| section | [Section](#stroeer.core.v1.Section) |  |  |
| fields | [Article.FieldsEntry](#stroeer.core.v1.Article.FieldsEntry) | repeated |  |
| body | [Body](#stroeer.core.v1.Body) |  |  |
| metadata | [Metadata](#stroeer.core.v1.Metadata) |  |  |
| elements | [Element](#stroeer.core.v1.Element) | repeated |  |
| keywords | [string](#string) | repeated |  |
| authors | [Author](#stroeer.core.v1.Author) | repeated |  |
| onwards | [int64](#int64) | repeated |  |






<a name="stroeer.core.v1.Article.FieldsEntry"></a>

### Article.FieldsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="stroeer.core.v1.Asset"></a>

### Asset



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [AssetType](#stroeer.core.v1.AssetType) |  |  |
| index | [int32](#int32) |  |  |
| fields | [Asset.FieldsEntry](#stroeer.core.v1.Asset.FieldsEntry) | repeated |  |
| metadata | [Metadata](#stroeer.core.v1.Metadata) |  |  |






<a name="stroeer.core.v1.Asset.FieldsEntry"></a>

### Asset.FieldsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="stroeer.core.v1.Author"></a>

### Author



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [uint64](#uint64) |  |  |
| first_name | [string](#string) |  |  |
| last_name | [string](#string) |  | alias vg-wort id profile picture |






<a name="stroeer.core.v1.Body"></a>

### Body



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| children | [BodyNode](#stroeer.core.v1.BodyNode) | repeated |  |






<a name="stroeer.core.v1.BodyNode"></a>

### BodyNode



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [string](#string) |  |  |
| text | [string](#string) |  |  |
| fields | [BodyNode.FieldsEntry](#stroeer.core.v1.BodyNode.FieldsEntry) | repeated |  |
| children | [BodyNode](#stroeer.core.v1.BodyNode) | repeated |  |
| elements | [Element](#stroeer.core.v1.Element) | repeated | inline-video, content|rich-links, gallery |






<a name="stroeer.core.v1.BodyNode.FieldsEntry"></a>

### BodyNode.FieldsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="stroeer.core.v1.Element"></a>

### Element



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [ElementType](#stroeer.core.v1.ElementType) |  |  |
| relations | [ElementRelation](#stroeer.core.v1.ElementRelation) | repeated |  |
| assets | [Asset](#stroeer.core.v1.Asset) | repeated |  |






<a name="stroeer.core.v1.Metadata"></a>

### Metadata



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| state | [string](#string) |  |  |
| valid_from | [google.protobuf.Timestamp](#google.protobuf.Timestamp) |  | editorial date: Gültig von |
| valid_to | [google.protobuf.Timestamp](#google.protobuf.Timestamp) |  | editorial date: Gültig bis |
| last_edited | [google.protobuf.Timestamp](#google.protobuf.Timestamp) |  | editorial date: Zuletzt bearbeitet |
| last_published | [google.protobuf.Timestamp](#google.protobuf.Timestamp) |  | editorial date: Zuletzt publiziert |
| created | [google.protobuf.Timestamp](#google.protobuf.Timestamp) |  | editorial date: Erstellungsdatum |
| updated | [google.protobuf.Timestamp](#google.protobuf.Timestamp) |  | editorial date: Aktualisierungsdatum |






<a name="stroeer.core.v1.References"></a>

### References



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| path | [string](#string) |  | article&#39;s path, e.g. /section/id_$ID/title.html |
| canonical | [string](#string) |  | article&#39;s canonical URL, may differ if external, e.g. https://www.giga.de/external.html |
| amp | [string](#string) |  | article&#39;s AMP URL, no pattern specified yet. |






<a name="stroeer.core.v1.Section"></a>

### Section



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| path | [string](#string) |  |  |
| label | [string](#string) |  |  |
| parent | [Section](#stroeer.core.v1.Section) |  |  |





 


<a name="stroeer.core.v1.AssetType"></a>

### AssetType


| Name | Number | Description |
| ---- | ------ | ----------- |
| ASSET_TYPE_UNSPECIFIED | 0 |  |
| ASSET_TYPE_IMAGE | 1 |  |
| ASSET_TYPE_VIDEO | 2 |  |
| ASSET_TYPE_URL | 3 |  |
| ASSET_TYPE_METADATA | 4 |  |



<a name="stroeer.core.v1.ContentSubType"></a>

### ContentSubType


| Name | Number | Description |
| ---- | ------ | ----------- |
| CONTENT_SUB_TYPE_UNSPECIFIED | 0 |  |
| CONTENT_SUB_TYPE_NEWS | 1 | Meldung/Nachricht — this is the default |
| CONTENT_SUB_TYPE_COLUMN | 2 | Kolumne |
| CONTENT_SUB_TYPE_REPORT | 3 | Bericht |
| CONTENT_SUB_TYPE_COMMENTARY | 4 | Kommentar |
| CONTENT_SUB_TYPE_INTERVIEW | 5 | Interview |
| CONTENT_SUB_TYPE_CONTROVERSY | 6 | Pro und Kontra/Streitgespräch |
| CONTENT_SUB_TYPE_STORY | 7 | Reportage |
| CONTENT_SUB_TYPE_RECENSION | 8 | Rezension/Kritik |
| CONTENT_SUB_TYPE_TAGESANBRUCH | 9 | Tagesanbruch |
| CONTENT_SUB_TYPE_ANALYSIS | 10 | Analyse |
| CONTENT_SUB_TYPE_SATIRE | 11 | Satire/Glosse |



<a name="stroeer.core.v1.ContentType"></a>

### ContentType


| Name | Number | Description |
| ---- | ------ | ----------- |
| CONTENT_TYPE_UNSPECIFIED | 0 |  |
| CONTENT_TYPE_ARTICLE | 1 |  |
| CONTENT_TYPE_IMAGE | 2 |  |
| CONTENT_TYPE_VIDEO | 3 |  |
| CONTENT_TYPE_GALLERY | 4 |  |
| CONTENT_TYPE_OEMBED | 5 |  |



<a name="stroeer.core.v1.ElementRelation"></a>

### ElementRelation


| Name | Number | Description |
| ---- | ------ | ----------- |
| ELEMENT_RELATION_UNSPECIFIED | 0 |  |
| ELEMENT_RELATION_OPENER | 1 |  |
| ELEMENT_RELATION_TEASER | 2 |  |
| ELEMENT_RELATION_INLINE | 3 |  |



<a name="stroeer.core.v1.ElementType"></a>

### ElementType


| Name | Number | Description |
| ---- | ------ | ----------- |
| ELEMENT_TYPE_UNSPECIFIED | 0 |  |
| ELEMENT_TYPE_ARTICLE | 1 |  |
| ELEMENT_TYPE_IMAGE | 2 |  |
| ELEMENT_TYPE_VIDEO | 3 |  |
| ELEMENT_TYPE_GALLERY | 4 |  |
| ELEMENT_TYPE_OEMBED | 5 |  |


 

 

 



<a name="stroeer/core/v1/core_article_service.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## stroeer/core/v1/core_article_service.proto



<a name="stroeer.core.v1.GetArticleRequest"></a>

### GetArticleRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |
| paths | [string](#string) | repeated |  |





 

 

 


<a name="stroeer.core.v1.ArticleService"></a>

### ArticleService
Service to manage core articles

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetArticle | [GetArticleRequest](#stroeer.core.v1.GetArticleRequest) | [Article](#stroeer.core.v1.Article) | Returns a core article by it&#39;s id |

 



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

