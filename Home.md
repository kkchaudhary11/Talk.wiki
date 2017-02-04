## **Update the individual item in the ng-repeat**

Inside the _ng-repeat_ to update an item the existing data should come in the _Bootstrap modal_ so the user don't have to type the existing things. By using _ng-modal_ it simply shows only first element of _ng-repeat_ for every element.

One solution of this is using the **$index** property of _ng-repeat_

`$scope.editedItem = {};
				$scope.editrow = function($index) {
					$scope.istrue = true;
					$scope.$index = $index;
					angular.copy($scope.blogsdata[$index], $scope.editedItem);
				}`

In this I've used two function 
* editrow()

editrow() is called when you click on edit button with the **$index** value `ng-click="editrow($index)` by this fucntion data is copied in the `$scope.editedItem`. So we can use it in bootstrap modal using _ng-modal_


[Example ](http://jsfiddle.net/p03o7rab/)
