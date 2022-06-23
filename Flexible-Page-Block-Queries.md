```js
query ArticleNewsDetail {
  entry(section: "article", slug: "turtles") {
    ... on article_article_Entry {
      id
      articleType
      title
      text: summary
      dateCreated
      heroImage {
        ... on heroImage_heroImage_BlockType {
          id
          image {
            ...Image
          }
        }
      }
      category: articleCategories {
        id
        title
        uri
      }
      byline: staffMember {
        id
        ... on staffMember_staffMember_Entry {
          id
          nameFirst
          nameLast
          fullName
        }
      }
      locations: associatedLocations {
        id
        title
        to: uri
        ... on location_location_Entry {
          id
          email
        }
      }
      department {
        id
        title
        uri
      }
      associatedStaffMember {
        ... on staffMember_staffMember_Entry {
          id
          email
          phone: phoneNumber
          jobTitle: staffMemberJobTitle
          nameFirst
          nameLast
          to: slug
          consultation: bookAConsultation
          departments: staffDepartment(orderBy: "level") {
            id
            title
          }
          locations: staffAssociatedLocations {
            id
            title
            to: slug
          }
          image: staffPortrait {
            ...Image
          }
        }
      }
      allFpb {
        ... on allFpb_associatedTopicCards_BlockType {
          id
          title
          uri
          typeHandle
        }
        ... on allFpb_bannerFeatured_BlockType {
          id
          title
          typeHandle
          uri
          status
        }
        ... on allFpb_cardWithImage_BlockType {
          id
          title
          typeHandle
          uri
          cardWithImage {
            ... on cardWithImage_cardWithImage_BlockType {
              id
              uri
              summary
              title
              typeHandle
              dateOrAuthor
              dateCreated
              articleEventOrExhibit {
                title
                uri
                typeHandle
                prev {
                  title
                  uri
                }
                next {
                  uri
                }
              }
            }
          }
        }
        ... on allFpb_form_BlockType {
          id
          slug
          title
          form
          dateCreated
          uri
          typeHandle
        }
        ... on allFpb_highlight_BlockType {
          id
          typeHandle
          uri
          status
          title
          highlight {
            ... on highlight_highlight_BlockType {
              id
              uri
              typeHandle
              title
              summary
              location {
                title
                uri
              }
              image {
                id
              }
              dateOrAuthor
              articleEventOrExhibit {
                title
              }
            }
          }
        }
        ... on allFpb_impactNumbersCarousel_BlockType {
          id
          uri
          typeHandle
          title
          status
          impactNumbersCarousel {
            ... on impactNumbersCarousel_impactNumbersCarousel_BlockType {
              id
              uri
              title
              impactNumber
              impactText
              typeHandle
              summary
              dateCreated
            }
          }
        }
        ... on allFpb_mediaGallery_BlockType {
          uri
          title
          typeHandle
          status
          summary
        }
        ... on allFpb_mediaWithText_BlockType {
          id
          dateCreated
          title
          typeHandle
          uri
          status
          summary
        }
        ... on allFpb_pullQuote_BlockType {
          id
          uri
          typeHandle
          slug
          status
          title
          language
          pullQuote {
            ... on pullQuote_pullQuote_BlockType {
              id
            }
          }
        }
        ... on allFpb_richText_BlockType {
          id
          uri
          typeHandle
          title
          richText
        }
        ... on allFpb_simpleCards_BlockType {
          id
          dateCreated
          uri
          typeHandle
          simpleCards {
            ... on simpleCards_internalServiceOrResource_BlockType {
              id
              title
              typeHandle
              uri
              dateCreated
            }
            ... on simpleCards_externalServiceOrResource_BlockType {
              id
              title
              uri
              typeHandle
              dateCreated
            }
          }
        }
        ... on allFpb_callToAction_BlockType {
          id
          uri
          title
          typeHandle
          callToAction {
            ... on callToAction_callToAction_BlockType {
              id
              uri
              typeHandle
              title
              titleCta
              dateCreated
            }
          }
        }
      }
    }
    allFpb {
      ... on allFpb_form_BlockType {
        id
        title
        form
      }
    }
  }
}

fragment Image on AssetInterface {
  id
  src: url(transform: "fullscreen")
  height(transform: "fullscreen")
  width(transform: "fullscreen")
  srcset(sizes: ["375", "960", "1280", "1920", "2560"])
  alt: title
  focalPoint
}
```