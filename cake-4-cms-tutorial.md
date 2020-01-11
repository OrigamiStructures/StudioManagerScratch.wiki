https://book.cakephp.org/4/en/tutorials-and-examples/cms/articles-controller.html#add-edit-action

fails because the tags association has not been created in the model yet

-

in firefox, the redirect after save always fails. The browser console says:

Failed to enumerate localStorage for host http://localhost: [Exception... "Component is not available"  nsresult: "0x80040111 (NS_ERROR_NOT_AVAILABLE)"  location: "JS frame :: resource://devtools/server/actors/storage.js :: populateStoresForHost :: line 1262"  data: no]

This error goes away if we use the cake server. So it is probably an apache config problem and might be solved with a vhost.

And sure enough, if we go to safari and direct to localhost we get the same kind of 'dropped connection' error.

- 

The rules do not make sense:

https://book.cakephp.org/4/en/tutorials-and-examples/cms/articles-controller.html#update-validation-rules-for-articles

allowEmpty and minimum size?
