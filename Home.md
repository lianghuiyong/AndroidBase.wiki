# 水波

```xml

android:background="?attr/selectableItemBackground"

android:foreground="?android:attr/selectableItemBackground"

```

# Dagger 

error

 cannot be provided without an @Provides- or @Produces-annotated method.

@Inject 标注类型必须为实体类

# 页面嵌套
```xml
    <ScrollView
        android:fillViewport="true"
        android:scrollbars="none">

        <LinearLayout
            android:descendantFocusability="blocksDescendants">

            <com.bigkoo.convenientbanner.ConvenientBanner/>

            <android.support.v7.widget.RecyclerView
                android:nestedScrollingEnabled="false"/>
        </LinearLayout>
    </ScrollView>
```