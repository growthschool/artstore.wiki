這二週的開發實作 & 作業，我們設定了許多 routes 的設定

e.g. :

```
  resources :products do
    member do
      post :add_to_cart
    end
  end

  resources :carts do
    collection do
      post :checkout
      delete :clean
    end
  end

  resources :orders do
    member do
      get :pay_with_credit_card
    end
  end
```

---

我們輸入 `rake routes` 可以取得 API 資料

| Prefix                     | Verb   | URI Pattern                                | Controller#Action           |
| -------------------------: | :----: | :----------------------------------------- | :-------------------------- |
| add_to_cart_product        | POST   | /products/:id/add_to_cart(.:format)        | products#add_to_cart        |
| pay_with_credit_card_order | GET    | /orders/:id/pay_with_credit_card(.:format) | orders#pay_with_credit_card |
| checkout_carts             | POST   | /carts/checkout(.:format)                  | carts#checkout              |
| clean_carts                | DELETE | /carts/clean(.:format)                     | carts#clean                 |


可以得知，當我們在 view 裡面寫入 prefix 的值，變成連結在瀏覽器點過去以後，就會幫你打到對應的 controller#action

e.g. :


```
# products/show.html.erb

<%= link_to("加入購物車",
            add_to_cart_product_path(@product),
            method: :post, class: "btn btn-lg btn-danger") %>


# products_controller.rb

  def add_to_cart
    @product = Product.find(params[:id])

    if !current_cart.items.include?(@product)
      current_cart.add_product_to_cart(@product)
      flash[:notice] = "你已成功將 #{@product.title} 加入購物車"
    else
      flash[:warning] = "你的購物車內已有此物品"
    end

    redirect_to :back
  end

---

# carts/index.html.erb

<%= link_to("確認結賬",
            checkout_carts_path,
            method: :post, class: "btn btn-lg btn-danger pull-right") %>

# carts_controller.rb

  def checkout
    @order = current_user.orders.build
    @info = @order.build_info
  end

```

---

## member 跟 collection 差別在哪裡?

以上面二個程式碼來說

"加入購物車" 按鈕的網址會是以下述方式呈現: ( member )

`/products/5/add_to_cart` <== 網址會有參數 ( 5 )

"確認結帳" 按鈕的網址會是以下述方式呈現: ( collection )

`/carts/checkout`


#### member 的 prefix 必須要帶參數

`add_to_cart_product_path(@product)`

所以可以在 controller 裡面用 params[:id] 來取得參數值
`@product = Product.find(params[:id])` 來找到特定的某一筆資料

通常用於對『單筆』資料做操作，像是

1. show 只列出某個商品頁
2. edit 只對某個商品做編輯
3. update 只對某商品做資料更新
4. delete 將某商品資料刪除
5. add_to_cart 只對某筆商品加入購物車

#### collection 的 prefix 可以不用帶參數

通常用於『複數資料』、『無資料』的情況下操作，像是

1. index 所有商品列表
2. new 新商品頁 (admin/products/new)
3. checkout 購物車商品結帳
4. clean 清空購物車


---

## 結論

可以這樣想:

只要是對『某單一筆』資料做操作的，設定成 member

只要是對『複數資料』或『無資料』的操作，設定成 collection


---

延伸閱讀：

[Rails101s 的 MVC 與 RESTful 概念](http://rails101s.logdown.com/posts/210714-mvc-restful)
