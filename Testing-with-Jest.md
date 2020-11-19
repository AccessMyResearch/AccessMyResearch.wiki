# Introduction
[Jest](https://jestjs.io/) is a simple [testing framework](https://vue-test-utils.vuejs.org), capable of testing not only JavaScript functions, but even whether or not certain Vue.js components are displayed as intended. These tests reside in the test folder. Here, you will find a separate file built to test each feature on its own. Additionally, you will find a folder called `__snapshots__` with a snapshot of each test that chooses to create one. Finally, there is a folder called `__mocks__` with a file called style.mock.js, which is used to prevent stylesheets from being read by Jest.
# Creating a Test
1. Identify what must be tested
2. Create a file called *\<Name of File being Tested\>*.test.js in the test folder
3. Paste in the following boilerplate code
```
import *Name of Object* from *File being tested*

describe ('Testing *what is being tested*, () => {

    test('*Specific aspect being tested*', () => {
        expect( *some fact* ).toBe( *something else* );
    })

})
```
4. Replace the words between the asterisks with the appropriate information
> By using more advanced techniques, such as [mounting](https://vue-test-utils.vuejs.org/api/options.html), you can test the methods in a [Vue.js component](https://vuejs.org/v2/guide/components.html) (See [Example #2](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Testing-with-Jest/#example))
# Notes
* A test file must include at least one test.
* You can describe as many types of tests as you want in one file.
* You can put as many tests in one description as you want.
* You can put as many expects statements in one test as you want.
* Any test can be *flipped*. For example: `expect(you).toBe('hello')` can be negated: `expect(you).not.toBe('hello')`
# Examples
**#1 Testing Standalone Code**
* This example code does not test any outside function. It only tests code from within the test file.
```
describe('Checking Math', () => {
    test('Simple Addition', () => {
        expect(1 + 4).toBe(5);
    });

    test('Simple Subtraction', () => {
        expect(6 - 2).toBe(4);
    });
});
```
**#2 Testing the Methods in a Vue.js Component**
* This example code tests the output the function, getUnignoreIcon when the method is passed in true and false.
```
import { shallowMount } from '@vue/test-utils';
import ManageIgnoredUsersTab from '@/components/Settings/ManageIgnoredUsersTab.vue'

describe('Testing Ignored Users Tab', () => {
    const wrapper = shallowMount(ManageIgnoredUsersTab);

    test('Eye icon switches', () => {
        expect(wrapper.vm.getUnignoreIcon(false)).toBe('eye-slash'); //user is ignored
        expect(wrapper.vm.getUnignoreIcon(true)).toBe('eye'); //user is not ignored
    })
})
```
> Check out the documentation to [learn more about mounting options in Vue.js](https://vue-test-utils.vuejs.org/api/options.html)
# What's Next?
1. **[Solving Common Issues](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Solving-Common-Issues)**