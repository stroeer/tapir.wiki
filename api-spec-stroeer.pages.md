> [!WARNING]
> **This package was renamed.** `stroeer.pages` is now split into `stroeer.page.article.v1`,
> `stroeer.page.section.v1` and `stroeer.page.stage.v1`. Read [the buf schema registry](https://buf.build/stroeer/tapir/docs/main:stroeer.core.v1)
> for the current definitions. Kept for historical context only.

# Protocol Documentation
<a name="top"></a>

## Table of Contents

- [stroeer/pages/section/v1/section_service.proto](#stroeer/pages/section/v1/section_service.proto)
    - [GetSectionPageRequest](#stroeer.pages.section.v1.GetSectionPageRequest)
    - [GetSectionPageResponse](#stroeer.pages.section.v1.GetSectionPageResponse)
  
    - [SectionPageService](#stroeer.pages.section.v1.SectionPageService)
  
- [stroeer/pages/section/v1/section_page.proto](#stroeer/pages/section/v1/section_page.proto)
    - [SectionPage](#stroeer.pages.section.v1.SectionPage)
    - [Stage](#stroeer.pages.section.v1.Stage)
    - [StageConfiguration](#stroeer.pages.section.v1.StageConfiguration)
    - [StageConfiguration.FieldsEntry](#stroeer.pages.section.v1.StageConfiguration.FieldsEntry)
  
- [stroeer/pages/article/v1/article.proto](#stroeer/pages/article/v1/article.proto)
    - [RelatedArticle](#stroeer.pages.article.v1.RelatedArticle)
  
    - [RelatedArticleRole](#stroeer.pages.article.v1.RelatedArticleRole)
  
- [stroeer/pages/article/v1/article_service.proto](#stroeer/pages/article/v1/article_service.proto)
    - [GetArticlePageRequest](#stroeer.pages.article.v1.GetArticlePageRequest)
    - [GetArticlePageResponse](#stroeer.pages.article.v1.GetArticlePageResponse)
  
    - [ArticlePageService](#stroeer.pages.article.v1.ArticlePageService)
  
- [Scalar Value Types](#scalar-value-types)



<a name="stroeer/pages/section/v1/section_service.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## stroeer/pages/section/v1/section_service.proto



<a name="stroeer.pages.section.v1.GetSectionPageRequest"></a>

### GetSectionPageRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| section_path | [string](#string) |  |  |






<a name="stroeer.pages.section.v1.GetSectionPageResponse"></a>

### GetSectionPageResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| section_page | [SectionPage](#stroeer.pages.section.v1.SectionPage) |  |  |





 

 

 


<a name="stroeer.pages.section.v1.SectionPageService"></a>

### SectionPageService


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetSectionPage | [GetSectionPageRequest](#stroeer.pages.section.v1.GetSectionPageRequest) | [GetSectionPageResponse](#stroeer.pages.section.v1.GetSectionPageResponse) |  |

 



<a name="stroeer/pages/section/v1/section_page.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## stroeer/pages/section/v1/section_page.proto



<a name="stroeer.pages.section.v1.SectionPage"></a>

### SectionPage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| stages | [Stage](#stroeer.pages.section.v1.Stage) | repeated |  |






<a name="stroeer.pages.section.v1.Stage"></a>

### Stage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| articles | [stroeer.core.v1.Article](#stroeer.core.v1.Article) | repeated |  |
| stage_configuration | [StageConfiguration](#stroeer.pages.section.v1.StageConfiguration) |  |  |
| stages | [Stage](#stroeer.pages.section.v1.Stage) | repeated |  |






<a name="stroeer.pages.section.v1.StageConfiguration"></a>

### StageConfiguration



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [StageConfiguration.FieldsEntry](#stroeer.pages.section.v1.StageConfiguration.FieldsEntry) | repeated |  |
| layout | [string](#string) |  |  |






<a name="stroeer.pages.section.v1.StageConfiguration.FieldsEntry"></a>

### StageConfiguration.FieldsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |





 

 

 

 



<a name="stroeer/pages/article/v1/article.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## stroeer/pages/article/v1/article.proto



<a name="stroeer.pages.article.v1.RelatedArticle"></a>

### RelatedArticle



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| article | [stroeer.core.v1.Article](#stroeer.core.v1.Article) |  |  |
| role | [RelatedArticleRole](#stroeer.pages.article.v1.RelatedArticleRole) |  |  |





 


<a name="stroeer.pages.article.v1.RelatedArticleRole"></a>

### RelatedArticleRole


| Name | Number | Description |
| ---- | ------ | ----------- |
| RELATED_ARTICLE_ROLE_UNSPECIFIED | 0 |  |
| RELATED_ARTICLE_ROLE_EDITORIAL | 1 |  |


 

 

 



<a name="stroeer/pages/article/v1/article_service.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## stroeer/pages/article/v1/article_service.proto



<a name="stroeer.pages.article.v1.GetArticlePageRequest"></a>

### GetArticlePageRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [int64](#int64) |  |  |






<a name="stroeer.pages.article.v1.GetArticlePageResponse"></a>

### GetArticlePageResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| article | [stroeer.core.v1.Article](#stroeer.core.v1.Article) |  |  |
| related_articles | [RelatedArticle](#stroeer.pages.article.v1.RelatedArticle) | repeated |  |





 

 

 


<a name="stroeer.pages.article.v1.ArticlePageService"></a>

### ArticlePageService


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetArticlePage | [GetArticlePageRequest](#stroeer.pages.article.v1.GetArticlePageRequest) | [GetArticlePageResponse](#stroeer.pages.article.v1.GetArticlePageResponse) |  |

 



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

