# Class selection report

Original: https://github.com/zxt0828/Food-order-System (uploaded snapshot; commit unknown). Original: 140 files, 117 class declarations, 21 interfaces, one enum, one annotation. Selected: 100 class declarations, 21 non-class supporting declarations (19 interfaces, one enum, one annotation), 121 Java files. All production sources.

Selection: retain core authentication, menus, cart, order/payment, mappers, services and infrastructure; remove reporting/workspace and unused DTOs first, then address-book controller. Conservative identifier-reference graph used to avoid removing referenced types; this is not compiler symbol resolution.

## Classes by package

| Package | Classes |
|---|---:|
| com.sky | 1 |
| com.sky.aspect | 1 |
| com.sky.config | 4 |
| com.sky.constant | 5 |
| com.sky.context | 1 |
| com.sky.controller.admin | 7 |
| com.sky.controller.notify | 1 |
| com.sky.controller.user | 7 |
| com.sky.dto | 18 |
| com.sky.entity | 11 |
| com.sky.exception | 12 |
| com.sky.handler | 1 |
| com.sky.interceptor | 2 |
| com.sky.json | 1 |
| com.sky.properties | 3 |
| com.sky.result | 2 |
| com.sky.service.impl | 8 |
| com.sky.task | 1 |
| com.sky.utils | 4 |
| com.sky.vo | 9 |
| com.sky.websocket | 1 |

## Exactly 100 selected classes

| Type | Fully qualified name | Original path |
|---|---|---|
| CLASS | com.sky.SkyApplication | `sky-server/src/main/java/com/sky/SkyApplication.java` |
| CLASS | com.sky.aspect.AutoFillAspect | `sky-server/src/main/java/com/sky/aspect/AutoFillAspect.java` |
| CLASS | com.sky.config.RedisConfig | `sky-server/src/main/java/com/sky/config/RedisConfig.java` |
| CLASS | com.sky.config.SwaggerConfig | `sky-server/src/main/java/com/sky/config/SwaggerConfig.java` |
| CLASS | com.sky.config.WebMvcConfiguration | `sky-server/src/main/java/com/sky/config/WebMvcConfiguration.java` |
| CLASS | com.sky.config.WebSocketConfiguration | `sky-server/src/main/java/com/sky/config/WebSocketConfiguration.java` |
| CLASS | com.sky.constant.AutoFillConstant | `sky-common/src/main/java/com/sky/constant/AutoFillConstant.java` |
| CLASS | com.sky.constant.JwtClaimsConstant | `sky-common/src/main/java/com/sky/constant/JwtClaimsConstant.java` |
| CLASS | com.sky.constant.MessageConstant | `sky-common/src/main/java/com/sky/constant/MessageConstant.java` |
| CLASS | com.sky.constant.PasswordConstant | `sky-common/src/main/java/com/sky/constant/PasswordConstant.java` |
| CLASS | com.sky.constant.StatusConstant | `sky-common/src/main/java/com/sky/constant/StatusConstant.java` |
| CLASS | com.sky.context.BaseContext | `sky-common/src/main/java/com/sky/context/BaseContext.java` |
| CLASS | com.sky.controller.admin.CategoryController | `sky-server/src/main/java/com/sky/controller/admin/CategoryController.java` |
| CLASS | com.sky.controller.admin.CommonController | `sky-server/src/main/java/com/sky/controller/admin/CommonController.java` |
| CLASS | com.sky.controller.admin.DishController | `sky-server/src/main/java/com/sky/controller/admin/DishController.java` |
| CLASS | com.sky.controller.admin.EmployeeController | `sky-server/src/main/java/com/sky/controller/admin/EmployeeController.java` |
| CLASS | com.sky.controller.admin.OrderController | `sky-server/src/main/java/com/sky/controller/admin/OrderController.java` |
| CLASS | com.sky.controller.admin.SetmealController | `sky-server/src/main/java/com/sky/controller/admin/SetmealController.java` |
| CLASS | com.sky.controller.admin.ShopController | `sky-server/src/main/java/com/sky/controller/admin/ShopController.java` |
| CLASS | com.sky.controller.notify.PayNotifyController | `sky-server/src/main/java/com/sky/controller/notify/PayNotifyController.java` |
| CLASS | com.sky.controller.user.CategoryController | `sky-server/src/main/java/com/sky/controller/user/CategoryController.java` |
| CLASS | com.sky.controller.user.DishController | `sky-server/src/main/java/com/sky/controller/user/DishController.java` |
| CLASS | com.sky.controller.user.OrderController | `sky-server/src/main/java/com/sky/controller/user/OrderController.java` |
| CLASS | com.sky.controller.user.SetmealController | `sky-server/src/main/java/com/sky/controller/user/SetmealController.java` |
| CLASS | com.sky.controller.user.ShopController | `sky-server/src/main/java/com/sky/controller/user/ShopController.java` |
| CLASS | com.sky.controller.user.ShoppingCartController | `sky-server/src/main/java/com/sky/controller/user/ShoppingCartController.java` |
| CLASS | com.sky.controller.user.UserController | `sky-server/src/main/java/com/sky/controller/user/UserController.java` |
| CLASS | com.sky.dto.CategoryDTO | `sky-pojo/src/main/java/com/sky/dto/CategoryDTO.java` |
| CLASS | com.sky.dto.CategoryPageQueryDTO | `sky-pojo/src/main/java/com/sky/dto/CategoryPageQueryDTO.java` |
| CLASS | com.sky.dto.DishDTO | `sky-pojo/src/main/java/com/sky/dto/DishDTO.java` |
| CLASS | com.sky.dto.DishPageQueryDTO | `sky-pojo/src/main/java/com/sky/dto/DishPageQueryDTO.java` |
| CLASS | com.sky.dto.EmployeeDTO | `sky-pojo/src/main/java/com/sky/dto/EmployeeDTO.java` |
| CLASS | com.sky.dto.EmployeeLoginDTO | `sky-pojo/src/main/java/com/sky/dto/EmployeeLoginDTO.java` |
| CLASS | com.sky.dto.EmployeePageQueryDTO | `sky-pojo/src/main/java/com/sky/dto/EmployeePageQueryDTO.java` |
| CLASS | com.sky.dto.GoodsSalesDTO | `sky-pojo/src/main/java/com/sky/dto/GoodsSalesDTO.java` |
| CLASS | com.sky.dto.OrdersCancelDTO | `sky-pojo/src/main/java/com/sky/dto/OrdersCancelDTO.java` |
| CLASS | com.sky.dto.OrdersConfirmDTO | `sky-pojo/src/main/java/com/sky/dto/OrdersConfirmDTO.java` |
| CLASS | com.sky.dto.OrdersPageQueryDTO | `sky-pojo/src/main/java/com/sky/dto/OrdersPageQueryDTO.java` |
| CLASS | com.sky.dto.OrdersPaymentDTO | `sky-pojo/src/main/java/com/sky/dto/OrdersPaymentDTO.java` |
| CLASS | com.sky.dto.OrdersRejectionDTO | `sky-pojo/src/main/java/com/sky/dto/OrdersRejectionDTO.java` |
| CLASS | com.sky.dto.OrdersSubmitDTO | `sky-pojo/src/main/java/com/sky/dto/OrdersSubmitDTO.java` |
| CLASS | com.sky.dto.SetmealDTO | `sky-pojo/src/main/java/com/sky/dto/SetmealDTO.java` |
| CLASS | com.sky.dto.SetmealPageQueryDTO | `sky-pojo/src/main/java/com/sky/dto/SetmealPageQueryDTO.java` |
| CLASS | com.sky.dto.ShoppingCartDTO | `sky-pojo/src/main/java/com/sky/dto/ShoppingCartDTO.java` |
| CLASS | com.sky.dto.UserLoginDTO | `sky-pojo/src/main/java/com/sky/dto/UserLoginDTO.java` |
| CLASS | com.sky.entity.AddressBook | `sky-pojo/src/main/java/com/sky/entity/AddressBook.java` |
| CLASS | com.sky.entity.Category | `sky-pojo/src/main/java/com/sky/entity/Category.java` |
| CLASS | com.sky.entity.Dish | `sky-pojo/src/main/java/com/sky/entity/Dish.java` |
| CLASS | com.sky.entity.DishFlavor | `sky-pojo/src/main/java/com/sky/entity/DishFlavor.java` |
| CLASS | com.sky.entity.Employee | `sky-pojo/src/main/java/com/sky/entity/Employee.java` |
| CLASS | com.sky.entity.OrderDetail | `sky-pojo/src/main/java/com/sky/entity/OrderDetail.java` |
| CLASS | com.sky.entity.Orders | `sky-pojo/src/main/java/com/sky/entity/Orders.java` |
| CLASS | com.sky.entity.Setmeal | `sky-pojo/src/main/java/com/sky/entity/Setmeal.java` |
| CLASS | com.sky.entity.SetmealDish | `sky-pojo/src/main/java/com/sky/entity/SetmealDish.java` |
| CLASS | com.sky.entity.ShoppingCart | `sky-pojo/src/main/java/com/sky/entity/ShoppingCart.java` |
| CLASS | com.sky.entity.User | `sky-pojo/src/main/java/com/sky/entity/User.java` |
| CLASS | com.sky.exception.AccountLockedException | `sky-common/src/main/java/com/sky/exception/AccountLockedException.java` |
| CLASS | com.sky.exception.AccountNotFoundException | `sky-common/src/main/java/com/sky/exception/AccountNotFoundException.java` |
| CLASS | com.sky.exception.AddressBookBusinessException | `sky-common/src/main/java/com/sky/exception/AddressBookBusinessException.java` |
| CLASS | com.sky.exception.BaseException | `sky-common/src/main/java/com/sky/exception/BaseException.java` |
| CLASS | com.sky.exception.DeletionNotAllowedException | `sky-common/src/main/java/com/sky/exception/DeletionNotAllowedException.java` |
| CLASS | com.sky.exception.LoginFailedException | `sky-common/src/main/java/com/sky/exception/LoginFailedException.java` |
| CLASS | com.sky.exception.OrderBusinessException | `sky-common/src/main/java/com/sky/exception/OrderBusinessException.java` |
| CLASS | com.sky.exception.PasswordEditFailedException | `sky-common/src/main/java/com/sky/exception/PasswordEditFailedException.java` |
| CLASS | com.sky.exception.PasswordErrorException | `sky-common/src/main/java/com/sky/exception/PasswordErrorException.java` |
| CLASS | com.sky.exception.SetmealEnableFailedException | `sky-common/src/main/java/com/sky/exception/SetmealEnableFailedException.java` |
| CLASS | com.sky.exception.ShoppingCartBusinessException | `sky-common/src/main/java/com/sky/exception/ShoppingCartBusinessException.java` |
| CLASS | com.sky.exception.UserNotLoginException | `sky-common/src/main/java/com/sky/exception/UserNotLoginException.java` |
| CLASS | com.sky.handler.GlobalExceptionHandler | `sky-server/src/main/java/com/sky/handler/GlobalExceptionHandler.java` |
| CLASS | com.sky.interceptor.JwtTokenAdminInterceptor | `sky-server/src/main/java/com/sky/interceptor/JwtTokenAdminInterceptor.java` |
| CLASS | com.sky.interceptor.JwtTokenUserInterceptor | `sky-server/src/main/java/com/sky/interceptor/JwtTokenUserInterceptor.java` |
| CLASS | com.sky.json.JacksonObjectMapper | `sky-common/src/main/java/com/sky/json/JacksonObjectMapper.java` |
| CLASS | com.sky.properties.AliOssProperties | `sky-common/src/main/java/com/sky/properties/AliOssProperties.java` |
| CLASS | com.sky.properties.JwtProperties | `sky-common/src/main/java/com/sky/properties/JwtProperties.java` |
| CLASS | com.sky.properties.WeChatProperties | `sky-common/src/main/java/com/sky/properties/WeChatProperties.java` |
| CLASS | com.sky.result.PageResult | `sky-common/src/main/java/com/sky/result/PageResult.java` |
| CLASS | com.sky.result.Result | `sky-common/src/main/java/com/sky/result/Result.java` |
| CLASS | com.sky.service.impl.AddressBookServiceImpl | `sky-server/src/main/java/com/sky/service/impl/AddressBookServiceImpl.java` |
| CLASS | com.sky.service.impl.CategoryServiceImpl | `sky-server/src/main/java/com/sky/service/impl/CategoryServiceImpl.java` |
| CLASS | com.sky.service.impl.DishServiceImpl | `sky-server/src/main/java/com/sky/service/impl/DishServiceImpl.java` |
| CLASS | com.sky.service.impl.EmployeeServiceImpl | `sky-server/src/main/java/com/sky/service/impl/EmployeeServiceImpl.java` |
| CLASS | com.sky.service.impl.OrderServiceImpl | `sky-server/src/main/java/com/sky/service/impl/OrderServiceImpl.java` |
| CLASS | com.sky.service.impl.SetmealServiceImpl | `sky-server/src/main/java/com/sky/service/impl/SetmealServiceImpl.java` |
| CLASS | com.sky.service.impl.ShoppingCartServiceImpl | `sky-server/src/main/java/com/sky/service/impl/ShoppingCartServiceImpl.java` |
| CLASS | com.sky.service.impl.UserServiceImpl | `sky-server/src/main/java/com/sky/service/impl/UserServiceImpl.java` |
| CLASS | com.sky.task.OrderTask | `sky-server/src/main/java/com/sky/task/OrderTask.java` |
| CLASS | com.sky.utils.AliOssUtil | `sky-common/src/main/java/com/sky/utils/AliOssUtil.java` |
| CLASS | com.sky.utils.HttpClientUtil | `sky-common/src/main/java/com/sky/utils/HttpClientUtil.java` |
| CLASS | com.sky.utils.JwtUtil | `sky-common/src/main/java/com/sky/utils/JwtUtil.java` |
| CLASS | com.sky.utils.WeChatPayUtil | `sky-common/src/main/java/com/sky/utils/WeChatPayUtil.java` |
| CLASS | com.sky.vo.DishItemVO | `sky-pojo/src/main/java/com/sky/vo/DishItemVO.java` |
| CLASS | com.sky.vo.DishVO | `sky-pojo/src/main/java/com/sky/vo/DishVO.java` |
| CLASS | com.sky.vo.EmployeeLoginVO | `sky-pojo/src/main/java/com/sky/vo/EmployeeLoginVO.java` |
| CLASS | com.sky.vo.OrderPaymentVO | `sky-pojo/src/main/java/com/sky/vo/OrderPaymentVO.java` |
| CLASS | com.sky.vo.OrderStatisticsVO | `sky-pojo/src/main/java/com/sky/vo/OrderStatisticsVO.java` |
| CLASS | com.sky.vo.OrderSubmitVO | `sky-pojo/src/main/java/com/sky/vo/OrderSubmitVO.java` |
| CLASS | com.sky.vo.OrderVO | `sky-pojo/src/main/java/com/sky/vo/OrderVO.java` |
| CLASS | com.sky.vo.SetmealVO | `sky-pojo/src/main/java/com/sky/vo/SetmealVO.java` |
| CLASS | com.sky.vo.UserLoginVO | `sky-pojo/src/main/java/com/sky/vo/UserLoginVO.java` |
| CLASS | com.sky.websocket.WebSocketServer | `sky-server/src/main/java/com/sky/websocket/WebSocketServer.java` |

## Supporting non-class types (excluded from scan)

| Type | Fully qualified name | Original path |
|---|---|---|
| ANNOTATION_TYPE | com.sky.annotation.AutoFill | `sky-server/src/main/java/com/sky/annotation/AutoFill.java` |
| ENUM | com.sky.enumeration.OperationType | `sky-common/src/main/java/com/sky/enumeration/OperationType.java` |
| INTERFACE | com.sky.mapper.AddressBookMapper | `sky-server/src/main/java/com/sky/mapper/AddressBookMapper.java` |
| INTERFACE | com.sky.mapper.CategoryMapper | `sky-server/src/main/java/com/sky/mapper/CategoryMapper.java` |
| INTERFACE | com.sky.mapper.DishFlavorMapper | `sky-server/src/main/java/com/sky/mapper/DishFlavorMapper.java` |
| INTERFACE | com.sky.mapper.DishMapper | `sky-server/src/main/java/com/sky/mapper/DishMapper.java` |
| INTERFACE | com.sky.mapper.EmployeeMapper | `sky-server/src/main/java/com/sky/mapper/EmployeeMapper.java` |
| INTERFACE | com.sky.mapper.OrderDetailMapper | `sky-server/src/main/java/com/sky/mapper/OrderDetailMapper.java` |
| INTERFACE | com.sky.mapper.OrderMapper | `sky-server/src/main/java/com/sky/mapper/OrderMapper.java` |
| INTERFACE | com.sky.mapper.SetmealDishMapper | `sky-server/src/main/java/com/sky/mapper/SetmealDishMapper.java` |
| INTERFACE | com.sky.mapper.SetmealMapper | `sky-server/src/main/java/com/sky/mapper/SetmealMapper.java` |
| INTERFACE | com.sky.mapper.ShoppingCartMapper | `sky-server/src/main/java/com/sky/mapper/ShoppingCartMapper.java` |
| INTERFACE | com.sky.mapper.UserMapper | `sky-server/src/main/java/com/sky/mapper/UserMapper.java` |
| INTERFACE | com.sky.service.AddressBookService | `sky-server/src/main/java/com/sky/service/AddressBookService.java` |
| INTERFACE | com.sky.service.CategoryService | `sky-server/src/main/java/com/sky/service/CategoryService.java` |
| INTERFACE | com.sky.service.DishService | `sky-server/src/main/java/com/sky/service/DishService.java` |
| INTERFACE | com.sky.service.EmployeeService | `sky-server/src/main/java/com/sky/service/EmployeeService.java` |
| INTERFACE | com.sky.service.OrderService | `sky-server/src/main/java/com/sky/service/OrderService.java` |
| INTERFACE | com.sky.service.SetmealService | `sky-server/src/main/java/com/sky/service/SetmealService.java` |
| INTERFACE | com.sky.service.ShoppingCartService | `sky-server/src/main/java/com/sky/service/ShoppingCartService.java` |
| INTERFACE | com.sky.service.UserService | `sky-server/src/main/java/com/sky/service/UserService.java` |

## Omitted original types

| Type | Fully qualified name | Original path |
|---|---|---|
| CLASS | com.sky.controller.admin.ReportController | `sky-server/src/main/java/com/sky/controller/admin/ReportController.java` |
| CLASS | com.sky.controller.admin.WorkSpaceController | `sky-server/src/main/java/com/sky/controller/admin/WorkSpaceController.java` |
| CLASS | com.sky.controller.user.AddressBookController | `sky-server/src/main/java/com/sky/controller/user/AddressBookController.java` |
| CLASS | com.sky.dto.DataOverViewQueryDTO | `sky-pojo/src/main/java/com/sky/dto/DataOverViewQueryDTO.java` |
| CLASS | com.sky.dto.OrdersDTO | `sky-pojo/src/main/java/com/sky/dto/OrdersDTO.java` |
| CLASS | com.sky.dto.PasswordEditDTO | `sky-pojo/src/main/java/com/sky/dto/PasswordEditDTO.java` |
| INTERFACE | com.sky.service.ReportService | `sky-server/src/main/java/com/sky/service/ReportService.java` |
| INTERFACE | com.sky.service.WorkspaceService | `sky-server/src/main/java/com/sky/service/WorkspaceService.java` |
| CLASS | com.sky.service.impl.ReportServiceImpl | `sky-server/src/main/java/com/sky/service/impl/ReportServiceImpl.java` |
| CLASS | com.sky.service.impl.WorkspaceServiceImpl | `sky-server/src/main/java/com/sky/service/impl/WorkspaceServiceImpl.java` |
| CLASS | com.sky.task.WebSocketTask | `sky-server/src/main/java/com/sky/task/WebSocketTask.java` |
| CLASS | com.sky.vo.BusinessDataVO | `sky-pojo/src/main/java/com/sky/vo/BusinessDataVO.java` |
| CLASS | com.sky.vo.DishOverViewVO | `sky-pojo/src/main/java/com/sky/vo/DishOverViewVO.java` |
| CLASS | com.sky.vo.OrderOverViewVO | `sky-pojo/src/main/java/com/sky/vo/OrderOverViewVO.java` |
| CLASS | com.sky.vo.OrderReportVO | `sky-pojo/src/main/java/com/sky/vo/OrderReportVO.java` |
| CLASS | com.sky.vo.SalesTop10ReportVO | `sky-pojo/src/main/java/com/sky/vo/SalesTop10ReportVO.java` |
| CLASS | com.sky.vo.SetmealOverViewVO | `sky-pojo/src/main/java/com/sky/vo/SetmealOverViewVO.java` |
| CLASS | com.sky.vo.TurnoverReportVO | `sky-pojo/src/main/java/com/sky/vo/TurnoverReportVO.java` |
| CLASS | com.sky.vo.UserReportVO | `sky-pojo/src/main/java/com/sky/vo/UserReportVO.java` |
