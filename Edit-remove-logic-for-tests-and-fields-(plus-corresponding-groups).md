Basically, we don't want to mess with any existing test results or field values. So, the logic will go as follows when a user makes an edit or deletion to field (note: field values are to fields as test results are to tests, the logic is identical here):

* **Case 1:** No field values use the field that was edited/deleted.

  In this case, we can just edit directly or delete the field record from the db since nothing depends on it for info.

* **Case 2:** Field values do use the field that was *edited*.

  In this case, we make a copy of the field record and make the edits to the new copy. Then, we put that field in the place of the old field in its field group. We mark the *old* field as hidden but do NOT delete it.

* **Case 3:** Field values do use the field that was *deleted*:

  In this case, we simply mark the field as hidden and remove it from its field group.

IMO, this conundrum is evidence that we should use one-to-many and allow for copying/pasting (which makes a new db record entirely) because this all becomes even more of an unintuitive mess if we use many-to-many. It is much simpler if a field must belong to a field group and a test must belong to a test group.