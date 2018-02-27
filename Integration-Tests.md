The list of functions that needed to be tested using integration tests are as follows:

1. lib.analysis.channel.response_time()
1. lib.analysis.channel.conv_len_conv_refr_time()
1. lib.analysis.network.degree_node_number_csv()
1. lib.analysis.network.identify_hubs_and_experts()
1. lib.analysis.network.message_number_graph()
1. lib.analysis.network.message_number_bins_csv()
1. lib.analysis.network.message_time_graph()
1. lib.analysis.user.keywords()
1. lib.analysis.user.keywords_clusters() [failure case]
1. lib.analysis.user.nick_change_graph()
1. lib.nickTracker.nick_tracker()
1. lib.vis.exponential_curve_fit_and_plot()
1. lib.vis.exponential_curve_fit_and_plot_x_shifted()
1. lib.vis.generate_log_plots()

Please note that the list has been generated using the criterion of maximum path coverage in the dependency graph. The idea is to select the minimum number of starting points so that the the paths constructed from these starting points to the leaf nodes cover all the paths in the dependency graph.

A few exceptions like lib.analysis.network.message_number_graph() and lib.analysis.user.keywords() were chosen because of their high total node degree in the dependency graph.