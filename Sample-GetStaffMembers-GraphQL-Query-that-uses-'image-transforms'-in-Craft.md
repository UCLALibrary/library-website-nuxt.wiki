This is mainly to show the usage of '[image transforms](https://craftcms.com/docs/3.x/image-transforms.html)' from Craft: https://craftcms.com/docs/3.x/graphql.html#query

```graphQL
query GetStaffMembers {
  entries(type: "staffMember") {
    id
    ... on staffMember_staffMember_Entry {
      id
      nameFirst
      nameLast
      email
      department {
        id
        title
      }
      staffMemberImage {
        ... on staffMemberImage_staffMemberImageContent_BlockType {
          id
          staffMemberImageTitle
          staffMemberImageAltText
          staffMemberImage {
            urlSmall: url @transform(transform: "small")
            urlMedium: url @transform(transform: "medium")
            urlLarge: url @transform(transform: "large")
            filename
            ... on mediaAndDocuments_Asset {
              id
              path
            }
          }
        }
      }
    }
  }
}
```

All the image transforms are defined here: https://test-craft.library.ucla.edu/admin/settings/assets/transforms