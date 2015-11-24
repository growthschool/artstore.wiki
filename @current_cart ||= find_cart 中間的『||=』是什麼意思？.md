我們在第二週定義了購物車 "current_cart" 的方法:

```
  def current_cart
    @current_cart ||= find_cart
  end

  private

  def find_cart
    cart = Cart.find_by(id: session[:cart_id])

    unless cart.present?
      cart = Cart.create
    end

    session[:cart_id] = cart.id
    cart
  end
```

其中的 `@current_cart ||= find_cart` 裡面的 `||=`

可以讀作 『或者等於』

```

@current_cart ||= find_cart

# 等同於

@current_cart || @current_cart = find_cart

```

他的邏輯判斷是這樣:

```
if @current_cart.nil?  # @current_cart 有沒有值
  find_cart            # 如果是空的(nil), 就執行 find_cart 這個方法
else
  return @current_cart # 如果有值，就回傳自己的值
end
```

