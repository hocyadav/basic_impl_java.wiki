1. take any class for UNIT test
2. if it has dependent then don't call that dependency(or facade) - solution: create a mock object 
3. Now create the actual object of a class that we want to test - then use above mock obj to call method

Note: when we call the dependency class method than by default it will call actual logic of that dependency instance method, but we are not testing that dependency class method, Solution: write when-then for that method (after step 2)

https://www.youtube.com/watch?v=DyuWgBHfxNQ


```java
@Test
	public void mock_argumentMatcher() {
		List list = mock(List.class);

		//when-then
		when(list.get(anyInt())).thenReturn("Hariom Yadav");//any int argument - output same
		when(list.get(any(Integer.class))).thenReturn("Hariom Yadav");//any int argument - output same

		System.out.println(list.get(0));//Hariom Yadav
		System.out.println(list.get(1));//Hariom Yadav

		assertEquals("Hariom Yadav", list.get(0));
		assertEquals("Hariom Yadav", list.get(1));
	}
```
calling same function but Return multiple result 
```java
@Test
	public void test_Answer() {
		ArrayList list = Mockito.mock(ArrayList.class);
		
		Mockito.when(list.size()).thenAnswer(new Answer<Integer>() {
			int count = 0;
			@Override
			public Integer answer(InvocationOnMock invocation) throws Throwable {
				return ++count;//*here based on count we can call different logic/service and return as result and test
			}
		});
		
		assertEquals(1, list.size());
		assertEquals(2, list.size());
		assertEquals(3, list.size());
	}
```

```java
@Test
	public void mockLinkedListClass_() {
		//mock creation
		LinkedList list = Mockito.mock(LinkedList.class);//class
		
		//stubbing
		Mockito.when(list.get(0)).thenReturn("hari");//*easy to understand
		Mockito.doReturn("om").when(list).get(1);
		Mockito.when(list.get(2)).thenReturn(new RuntimeException());
		
		System.out.println(list.get(0));
		System.out.println(list.get(1));
		System.out.println(list.get(999));//null
		System.out.println(list.get(2));
		
		Mockito.verify(list).get(0);
		Mockito.verify(list).get(1);
		Mockito.verify(list).get(2);
		//Mockito.verify(list, Mockito.times(4)).get(Mockito.anyInt());//called in sysout I think??
	}
```
```java
//*imp
	@Test(expected = RuntimeException.class)//4 : catching exception here 
	public void test_Exception() {
		List list = mock(List.class);//1.
		when(list.get(anyInt())).thenThrow(new RuntimeException("ex msg"));//2.
		list.get(0);//3.it will throw RT exception
		//list.get(1);//it will throw RT exception
	}
```

SPY
```java
@Test
	public void testSpy1() {
		List<String> list = new ArrayList<>();
		List<String> listspy = Mockito.spy(list);
		
		listspy.add("hari");//actual add is called - we are not stubbing method of list
		listspy.add("om");

		Mockito.verify(listspy).add("hari");//verify that method is called or not
		Mockito.verify(listspy).add("om");
		Mockito.verify(listspy, Mockito.never()).add("yadav");
		
		assertEquals(2, listspy.size());
	}
```
Argument craptor
```java
@Test
	//https://www.youtube.com/watch?v=Qq0uziWeMAA&list=PLBXh307tT1zWvWUDMFdvEC1ia972E8kGS&index=2&t=0s
	public void testSpy1_ArgumentCaptor() {
		List<String> list = new ArrayList<>();
		List<String> listspy = Mockito.spy(list);
		
		listspy.add("hari");//actual add is called - we are not stubbing method of list
		
		ArgumentCaptor<String> arg = ArgumentCaptor.forClass(String.class);//this arg will store single string value and later we can use to in assert to test
		
		Mockito.verify(listspy).add(arg.capture());//store that add string argument into argumetcaptor
		
		assertEquals("hari", arg.getValue());//compare argument captor value 
	}
```