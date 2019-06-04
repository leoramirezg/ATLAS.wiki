Input
 REGION PARAMETERS
  region_origin_latitude_deg  =  -7000e3
  region_origin_longitude_deg =  -7000e3
  region_depth_m              = 0
  region_length_east_m        = 14000e3
  region_length_north_m       = 14000e3
  region_depth_deep_m         = 14000e3
  region_surface_corners =
 -7000e3 -7000e3
 -7000e3  7000e3
  7000e3  7000e3
  7000e3 -7000e3
 
 # SIMULATION PARAMETERS 

  simulation_wave_max_freq_hz    = 0.0025
  simulation_node_per_wavelength = 5 
  simulation_shear_velocity_min  = .01
  simulation_start_time_sec      = 0 
  simulation_end_time_sec        = 30000
  simulation_delta_time_sec      = 1
 
  #############################################################################
  #                                                                           #
  # Database parameters
  #                                                                           #
  #############################################################################
  
  database_path=/home/lramirezg/Desktop/working/ATLAS/example/database/

  ################################################################################
  # Output Matrix Information
  ###############################################################################
  output_matrices_coords_inputdirectory= /home/lramirezg/globalhercules/input/
  output_matrices_directory            = /home/lramirezg/globalhercules/output/planes/
  output_matrices_number               = 1
  output_matrices_print_rate           = 2

  ###############################################################################
  # SOURCE DESCRIPTION
  ###############################################################################
  source_function_type = discrete
  source_type_of_source = srfh
  source_number_of_point_sources = 12

 ###############################################################################
  # SOURCE FILTER RELATED (ONLY BUTTERWORTH )
  ###############################################################################
 
  source_directory        =/home/lramirezg/ATLAS/example/input/
  source_directory_output =/home/lramirezg/ATLAS/example/output/forces/
  source_is_filtered                   = 0	
  source_filter_threshold_frequency    = .5
  source_filter_number_of_poles        = 6

###############################################################################
# DEBUG
 ##############################################################################
debug_pathdirectory= /home/lramirezg/Desktop/working/ATLAS/example/output/debug/

monitor_file =/home/lramirezg/Desktop/working/ATLAS/example/output/monitor.mon


